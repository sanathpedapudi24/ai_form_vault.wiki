# Roadmap

Status, not promises. Anything not marked shipped is an idea, not a commitment.

---

## Shipped

### 4.1.1 — current
- Signed release pipeline end to end: tests → lint → debug APK → signed release → GitHub Release.
- Release keystore provisioned and stored as repository secrets; `apksigner verify` is a hard gate.
- OCR pipeline fixed and made buildable after the Compose rebuild; adaptive pass ordering verified on-device behaviour.

### 4.1.0 — Kotlin/Compose rebuild
- Native Kotlin + Jetpack Compose rewrite, replacing the earlier Flutter app.
- Document vault with categories and multi-page documents.
- On-device OCR with per-document fact extraction and a review-before-save step.
- Profile derivation with cross-document mismatch detection and manual-override precedence.
- Relationship suggestions from your own documents, unconfirmed until accepted.
- In-app *Fill a form* and system-wide autofill with a strict shareability fence.
- Expiry reminders at 90/30/7/0 days.
- PIN + biometric lock, encrypted backup/export, wipe.

---

## Known gaps

These are understood limitations, not surprises:

| Gap | Impact | Notes |
|---|---|---|
| Whole vault is one encrypted JSON in memory | Fine for hundreds of documents; degrades beyond that | Documented in `Store.kt`; the intended fix is Room + SQLCipher |
| Backup is built in memory | A very large vault could spike memory during export | Streaming writer would fix it |
| No PIN recovery | Forgetting the PIN means wipe | Deliberate: no account exists to recover through |
| Heuristic extraction | Unusual layouts will mis-read fields | Mitigated by mandatory review; a mis-read never becomes a silent wrong record |
| 4-digit PIN | Small keyspace | Defended by escalating cooldown, not by length |
| No tablet/foldable layout work | Single-column UI on large screens | Compose makes this tractable later |

---

## Candidates for next

Roughly ordered by value-to-effort, all unstarted:

1. **Search and fill in regional languages** — ML Kit supports Devanagari and other scripts; Hindi and Marathi documents and forms are a large share of the real use case.
2. **Batch import** — point at a folder or a multi-page PDF and file each document without repeating the flow.
3. **Per-document field re-scan** — fix one bad field from the document view instead of re-scanning the whole page.
4. **Duplicate detection** — warn when the same document number is scanned twice.
5. **Storage migration** — move to Room + SQLCipher for vaults beyond a few hundred documents.
6. **Household view** — group documents by person into a printable/shareable summary for a specific application.
7. **Wear/quick-tile shortcut** — open the digital ID without unlocking the whole app.

---

## Explicitly not planned

Worth stating plainly, given the product's premise:

- **Cloud sync or a web dashboard.** Contradicts the no-server design.
- **Account-based recovery.** There is no account, and adding one would require a server that holds something worth attacking.
- **Selling or sharing document data in any form.** No telemetry, no advertising SDK, no analytics.
- **Automatic form submission.** Fill is always a suggestion the user taps; the app never submits on your behalf.
