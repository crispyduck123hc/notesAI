# Architecture

One Kotlin Multiplatform codebase; each subsystem gets a section here. Sections marked *(stub)* are headings to be filled in later.

---

## Sync Engine

### The model: optimistic concurrency over Drive `appDataFolder`

Each device keeps notes in a local SQLite database and syncs through a hidden folder inside the user's own Google Drive. There is no central server. Every record is one small JSON file on Drive; the sync engine reconciles local state with the Drive listing on each pass.

Two local tables carry the whole design:

- **Outbox** — a durable queue of local changes owed to the remote. Every write (edit, create, delete) queues a row. It is the source of truth for "work owed"; a queued row survives crashes, kills and offline spells.
- **Baseline** — for each entity, the remote revision (`version` on the Drive file) this device last saw. Change detection is always *against the baseline*, never against wall clocks, so a device with a wrong clock cannot win by accident.

Deletions are **tombstones** on both sides: a deleted record is still a file, carrying `deletedAt`, which is how an offline device learns about a deletion.

### The decision matrix

Each pass runs `remote.list()`, then decides per entity from three signals:

- `isDirty` — an outbox row exists (local change not yet confirmed pushed)
- `remoteChanged` — remote file's version ≠ baseline (another device wrote since we last saw it)
- `remoteMissing` — baseline exists but the remote file is gone from the listing

```kotlin
when {
    isDirty && remoteChanged   -> CONFLICT      // edited here AND changed there
    isDirty && remoteMissing   -> CONFLICT      // edited here, gone there (delete-vs-edit question)
    isDirty                    -> PUSH          // edited here, remote unchanged
    remoteChanged              -> PULL          // untouched here, changed there
    remoteMissing              -> RECONCILE     // alive here, absent there, untouched by us
    else                       -> nothing to do // baseline matches both sides
}
```

No problems when state is simply dirty, remote-changed, remote-missing or nothing happened. Problems arise when both sides changed — that is the lost-update case the outbox + baseline design exists to catch.

### PUSH

**Entered when:** `isDirty && !remoteChanged && !remoteMissing`.

Outbox content is uploaded (create or overwrite the remote file), then the new baseline is set locally and the outbox row is cleared. A settle window (debounce) holds back changes younger than a threshold so a burst of edits coalesces into one push; pulls are never delayed. The note's text is fingerprinted *before* the request so a later pass can recognise its own write if the response is lost (see Conflicts).

### PULL

**Entered when:** `remoteChanged && !isDirty`.

The remote file is downloaded and applied locally (new uuid ⇒ created elsewhere; changed version ⇒ edited elsewhere), and the baseline advances to the remote revision. Folders pull before notes so a pulled note can resolve its parent; pulls run before pushes so remote structure exists before anything writes against it. Deletions arrive as tombstone files and are applied as soft deletes.

### CONFLICT RESOLUTION

**Entered when:** `isDirty && remoteChanged` (edited here, changed there) or `isDirty && remoteMissing` (edited here, gone there).

The stage compares local with remote content hashes to first check the edge case where the content *was* pushed but the local baseline update never completed (request went through, response lost, or app killed mid-pass):

- **Hashes equal** — not a real conflict. Adopt the remote entry as the baseline, clear the outbox, stand down. This check is what prevents one note duplicating into copies of itself after a restart.
- **Hashes differ** — assume a different device wrote during that time. For note content: **keep-both** — last-writer-wins (later `updatedAt`, uuid as tie-breaker, so every device converges) decides which text becomes *the* note; the losing text is preserved as a conflicted copy (`conflictOf`) published as its own file. For anything structural (folder changed on both sides, delete racing an edit, remote-missing while alive locally): parked in a conflict inbox for a human decision; the local change stays queued until resolved.
- **Both deleted** — agreement; push the tombstone. **One deleted, one edited** — deferred to the user (`delete-vs-edit`).

An outbox row is never dropped on failure. After a failed request, `adoptIfTheWriteLanded` re-checks whether the remote now holds exactly what was being written — a timeout says nothing about what the server did with the bytes — and if so adopts the baseline instead of re-queueing a duplicate.

### RECONCILE

**Entered when:** `remoteMissing && !isDirty && !localDeleted`. Absence from Drive is never silently read as a deletion — a bad listing would delete notes wholesale. It becomes a `remote-missing` question for the user instead of an automatic action.

### What triggers a sync pass at all

App start, the window regaining focus, a 60-second interval, a best-effort flush on close on desktop, plus a **wake-up** signal: `SyncWakeup` watches the outbox row count and fires two passes per burst (one immediately — draining a queue left by a crash or offline spell; one after the settle window — publishing the edit that was too young to publish at first). A mutex guarantees only one pass runs at a time; a shutdown deadline budget stops a pass from starting requests it cannot finish — unfinished work stays queued for the next pass.

### Files

| File | Role |
|---|---|
| `sync/NoteSyncEngine.kt` | The pass: decide push/pull/conflict, then apply |
| `sync/SyncFiles.kt` | Remote file format and its encoding |
| `sync/SyncWakeup.kt` | Outbox → wake-up signal |
| `sync/DriveRemote.kt` / `SyncRemote.kt` | Remote abstraction (real Drive vs test fakes) |
| `drive/DriveClient.kt` | Thin Drive v3 REST client, scoped to `appDataFolder` |

---

## Auth

### The model: bring-your-own credentials, one slot per grant

There is no auth server of ours. Every user creates their own OAuth clients (a Google client for Drive and AI, a GitHub App for the issue mirror) and pastes their ids into git-ignored `local.properties` (`google.desktop.clientId/Secret`, `github.clientId/Secret`); the build generates an internal `LocalSecrets` object from it. Desktop "installed app" client secrets are not truly confidential — PKCE is the actual protection, and the *user's* consent is the authority.

Every grant lives in its own **credential slot** (`TokenSlot`: `GOOGLE`, `AI`, `GITHUB`) so they are independent by construction: re-consenting, refreshing, expiring or revoking one never disturbs the others. Slots are backed by the platform's secure storage through the `TokenStore` interface:

| Platform | Implementation |
|---|---|
| macOS | login Keychain via the `/usr/bin/security` CLI (no JNI dependency) |
| Android | AES/GCM key in the **Android Keystore** (the key never leaves secure hardware); ciphertext in SharedPreferences |
| iOS | native Keychain via cinterop |
| desktop (non-mac) | 0600 file under the home directory — dev-grade, flagged for replacement (DPAPI/libsecret) |

The interface exists so the storage swap is a one-line change; the only plaintext-SQLite-style fallback is the development-grade file store, documented as such in its own code.

### Google (Drive): authorization code + PKCE

`GoogleAuthManager` drives the flow (`GoogleOAuth.kt` / `GoogleAuthManager.kt`):

1. **Authorization URL** — S256 code challenge, random `state` (CSRF protection), `access_type=offline` + `prompt=consent` so Google actually issues a refresh token.
2. **Loopback redirect** — a one-shot HTTP server on `127.0.0.1:8765` catches the redirect; the `state` is verified, and a mismatch aborts rather than silently failing.
3. **Code exchange** — at Google's token endpoint (the client secret, where the platform requires it).
4. **Persist** — `AuthTokens` (access, refresh, expiry, email, scope) into the slot.

Scopes: `drive.appdata` + `openid`/`email`, and the app **requires only `drive.appdata`** — the identity scopes are cosmetic (they show the address in the sidebar). The grant comparison normalizes OpenID Connect's expanded scope spellings (Google records `…/userinfo.email` for a requested `email`): a *strict* comparison here once demanded a fresh sign-in on every launch, which is why this check is a warning, not a gate.

Launch and lifetime:

- `restore()` rebuilds the signed-in account from the slot; nothing is re-consented at launch.
- `needsReauthorization()` is a **warning the user decides on** — deciding for them (clearing the sign-in, refusing to open their notes) turns a wrong guess into a lockout, and this check has been wrong once.
- `accessToken()` refreshes when within 60 s of expiry and saves the refreshed tokens back; a rejected refresh throws with guidance instead of pretending to be signed out — an OAuth client in Google's **Testing** mode expires refresh tokens after 7 days, which presents as "it worked last week and is broken now".
- `signOut()` clears the account's grants (Drive **and** AI) — the AI grant is account-scoped and must not outlive the account.

Account scoping rides the same identity: each account's database is named after it, and a mismatch refuses to sync rather than risk mixing two people's notes.

### AI: a second Google grant, consented on demand

The AI features run on **their own grant** in `TokenSlot.AI`, deliberately separate from the Drive sign-in: a user who never touches AI never sees a wider consent screen, and the two grants expire, refresh and can be revoked independently.

- `enableAi()` runs the same grant machinery pointed at the AI slot with `cloud-platform` + `generative-language.retriever` — the pair that is both accepted by the consent configuration and accepted by the Gemini API (a bare `generative-language` scope is refused by the consent configuration; a `cloud-platform`-only token is refused by the API with "insufficient authentication scopes" — both learned live).
- `needsAiAuthorization()` is checked **lazily** — when the user reaches for AI in settings — never at sign-in, so the base grant stays minimal.
- `aiAccessToken()` refreshes per-slot, with its own failure guidance ("so AI features are unavailable").
- The grant is the setting: the sidebar's "Enable AI…" runs the consent; there is no separate toggle to disagree with the consent screen.

### GitHub: a user-to-server token, deliberately not installation tokens

`GitHubAuthManager` runs a GitHub App authorization-code + PKCE flow through the same loopback helper, then asks GitHub who the user is so the UI can show a login. The client secret is required by GitHub's token endpoint even with PKCE; for a distributed client it is not truly confidential, and PKCE carries the security. **Installation tokens are explicitly avoided** — they would need the GitHub App's private key, which cannot ship in a desktop or mobile binary. The user token is limited to what the user installed the app on and what was granted; linking repositories enumerates the installations that token can see.

### What this architecture buys

- **No server, no shared secret for a server flow**: users own their consents; Google and GitHub talk to the user's own projects.
- **Grant independence**: Drive, AI and GitHub tokens have separate lifecycles and separate failure modes, each with its own readable error.
- **Secure at rest on all three platforms**, with the storage interface isolating the platform specifics.
- **Honest failure states**: refresh failures, scope gaps and state mismatches surface as user-decidable messages, never as silent lockouts or silent fallbacks.

| File | Role |
|---|---|
| `auth/GoogleAuthManager.kt` | Google grants: Drive sign-in, AI enablement, per-slot refresh |
| `auth/GoogleOAuth.kt` | Scope constants, authorization URLs, PKCE, the platform `expect`s |
| `auth/GitHubAuthManager.kt` / `GitHubOAuth.kt` | The GitHub App user-to-server flow |
| `auth/TokenStore.kt` + platform actuals | Slot-based secure storage (Keychain / Keystore / files) |
| `auth/Pkce.kt`, `auth/Sha256.kt` | RFC 7636 helpers (S256 only) |
| `auth/OAuthModels.kt` | Token/response DTOs |

---

## GitHub integration *(stub)*

Optional per-account link (`auth/GitHubAuthManager.kt`, `github/`). Pull issues into the note tree as issue notes; push edits back. Pull skips rows with local edits unless forced; push never silently overwrites — anything that moved or was refused is reported, the user decides.

---

## Data layer *(stub)*

SQLite (SQLDelight) via `data/NoteRepository.kt`; every write queues an outbox entry. Folder/note tree, tombstones, per-account scoping (`AccountScope.kt`).

---

## Editor *(stub)*

Plain-string document; input/output transformations for list markers, tabs and checklist glyphs (`ui/editor/`). Overlay plan in `response.md` (text field + overlay, phases 0–6).

---

## Update checker *(stub)*

Semantic-version check against the released site (`update/`).

---

## AI assistance *(future, not yet built)*

LLM-assisted note generation and manipulation, on top of the plain-string document model.
