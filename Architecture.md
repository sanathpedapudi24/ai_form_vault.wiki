# Architecture

A single-module Android app: pure Kotlin, Jetpack Compose for UI, no DI framework, no database, no networking. State lives in one observable object and one encrypted file.

---

## Module layout

```
app/src/main/java/com/aiformvault/
├── MainActivity.kt      Entry point; sets content, locks on resume
├── Model.kt             Domain types: documents, people, facts, profile derivation
├── Store.kt             Encrypted persistence, image storage, backup import/export
├── Lock.kt              PIN hashing, cooldown, feature toggles
├── Ocr.kt               ML Kit wrapper + adaptive multi-pass image pipeline
├── Extractor.kt         Text → document type + facts (regex + heuristics)
├── Matching.kt          Label→fact mapping, fuzzy names, on-device search
├── Services.kt          System autofill service + expiry reminder worker
└── ui/
    ├── Main.kt          AppState, navigation stack, screens
    ├── Gate.kt          Onboarding, PIN setup, lock screen
    ├── Profile.kt       Profile screen, mismatches, export/import
    ├── Docs.kt          Document view, review screen, digital ID
    ├── SnapFill.kt      In-app "fill a form" screen
    ├── Common.kt        Shared cards, rows, inputs, brand constants
    ├── Theme.kt         Material 3 theme, colour scheme
    └── AuroraBackground.kt  Decorative background
```

Tests live in `app/src/test/java/com/aiformvault/` and are pure JVM — no Android emulator or Robolectric:

| File | Tests | Covers |
|---|---|---|
| `ExtractorTest.kt` | 11 | OCR text → document type and facts, per document type |
| `MatchingTest.kt` | 10 | Label matching, name fuzziness, search |
| `FeedbackTest.kt` | 9 | Manual-fact precedence, mismatch detection, profile derivation |

---

## Data model

`Model.kt` holds the whole domain. Everything is immutable data plus pure functions — which is why the tests need no Android.

```
VaultData
├── documents : List<Document>   id, type, category, title, ownerId, facts[], pages, note, createdAt
├── people    : List<Person>     id, name, relation, confirmed, evidence
├── manual    : List<ManualFact> key, value, savedAt
└── fieldsFilled : Int
```

- `DocType` → `Category` mapping is fixed (an Aadhaar is always *Identity*).
- `FactKey` carries two flags that drive UI and autofill behaviour:
  - `sensitive` — masked in the UI to the last four characters
  - `shareable` — may be offered through system autofill
- `expectedFacts` records what each document type normally prints, so the review screen can say what was *not* found.
- `whereToFind` maps a detail to the document that usually carries it, shown when a form field is empty.

### Derived, not stored

The profile is computed, never persisted:

```
profile(data)    = own documents' facts + manual facts
bestFacts(data)  = per key: manual entry wins, else the latest document
mismatches(...)  = keys whose values disagree, when no manual entry settles them
```

Keeping these as functions means an edit to one document instantly and consistently updates the profile, the autofill payload and the mismatch list — there is no second copy to keep in sync.

### People

`Person.confirmed = false` means *suggestion*. `suggestRelations()` only proposes people from the owner's own documents, skips anyone already known, and stores the evidence string that justified the suggestion. Unconfirmed people never contribute to the profile.

---

## Storage

`Store.kt` — one encrypted JSON file plus one encrypted file per page image.

```
filesDir/vault.bin            AES-256-GCM, Android Keystore key, alias "vault"
filesDir/img/<docId>_<page>.bin   same key; JPEG q88, max side 2000px
```

- **Key**: AES-256 in the Android Keystore (`AndroidKeyStore`), GCM mode, no padding. Hardware-backed on devices that support it. The key is generated on first use and never leaves the keystore.
- **Envelope**: `iv || ciphertext` — a fresh 12-byte IV per write, 128-bit GCM tag.
- **Atomic writes**: bytes go to `*.tmp` then rename, so a crash mid-write cannot leave a half-written vault.
- **Images are re-encoded** before encryption (≤2000px, JPEG q88) — readable, but the vault stays small.
- **Wipe** deletes `filesDir`, `cacheDir` and the keystore entry. Without the key, leftover ciphertext is useless.

### Why one JSON file

Deliberate trade-off, documented in the source: a whole-vault encrypted JSON held in memory is simple and fast for hundreds of documents. Beyond that it should become Room + SQLCipher. Scans are the bulk of the bytes, and those are already separate files.

### Backup format

`.aivault` = `"AIVAULT1"` + 16-byte random salt + AES-256-GCM ciphertext of a zip containing `vault.json` and `img/<docId>_<page>.jpg`.

- Key derived with **PBKDF2-HMAC-SHA256, 210,000 iterations**, 256-bit.
- Import is a **merge**, not a restore-over: documents and people not already present are added, page images are re-encrypted under the device key, duplicate manual facts are dropped, and a restored "Me" is folded into the existing "Me" so you never end up with two owners.
- A wrong passphrase is reported as exactly that.

---

## State and navigation

`AppState` (in `ui/Main.kt`) is a single Compose-observable object holding the loaded `VaultData`, the navigation stack, and the current gate. Screens are plain composables that read it.

Routes: `Home`, `Vault`, `Search`, `Profile` (bottom tabs), plus `Doc`, `DigitalId`, `Review`, `Scanning`, `Relationships`, `SnapFill` pushed on the stack. Back pops the stack; tab switches reset it.

---

## Scan flow

```
scan/import → Ocr.text(pages) → extract(text) → Route.Review
                                                 ↓ user confirms
                              Store.saveImages() + Store.save(vault)
```

The scanning route shows staged progress ("Reading the text.", "Understanding the document.", "Organizing.") because OCR is genuinely slow on low-end hardware.

---

## Permissions

| Permission | Why |
|---|---|
| `POST_NOTIFICATIONS` | Expiry reminders (API 33+; reminders are silently skipped if denied) |
| `USE_BIOMETRIC` | Optional fingerprint/face unlock |

No internet permission is requested. The app cannot phone home even in principle.

---

## Background work

One unique periodic WorkManager job, `"expiry"`, running daily with `ExistingPeriodicWorkPolicy.KEEP`. It reads the vault, compares each document's expiry against 90/30/7/0-day thresholds, and posts one notification per document per threshold, recorded in a `reminded` preferences file so nothing repeats.
