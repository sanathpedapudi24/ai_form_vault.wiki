# Features

Everything below runs on the device. There is no feature in this app that contacts a server.

---

## Documents it understands

| Document | Category | Details it tries to read |
|---|---|---|
| Aadhaar card | Identity | Name, date of birth, gender, Aadhaar number |
| PAN card | Identity | Name, father's name, date of birth, PAN |
| Voter ID (EPIC) | Identity | Name, father's name, gender, EPIC number |
| Driving licence | Identity | Name, date of birth, licence number, valid-until |
| Passport | Travel | Name, date of birth, gender, passport number, valid-until |
| Vehicle RC | Vehicle | Vehicle registration number, owner details |
| Marksheet | Education | Name, roll number |
| Bank passbook | Finance | Account holder, account number, IFSC, bank name |

Anything else can still be filed under *Other* — the scan is stored and encrypted, you just type the details yourself.

Categories for organising: Identity, Education, Vehicle, Travel, Finance, Medical, Other.

---

## Capture

- **Document scanner** — Google's on-device scanner handles edge detection, perspective correction and cropping, and can import straight from the gallery.
- **Multi-page** — a document can hold several pages (front and back of an Aadhaar, multiple passbook pages).
- **PDF import** — pages of a PDF are rendered and OCR'd individually (up to the first 5 pages).
- **You approve what is saved** — every extracted value appears on a review screen first. Nothing is written to the vault until you confirm, and every field is editable there.

---

## Profile and conflict detection

Details from your **own** documents form your profile. Someone else's documents never leak into it.

- If two documents disagree about the same detail, the app shows a **mismatch** rather than silently picking one. You see which document said what.
- If you correct a value by hand, your correction wins permanently and settles the disagreement. Manual entries are never overridden by later scans.
- Sensitive identifiers are masked in the UI (all but the last four characters).

---

## Relationships

- Father, mother and spouse names printed on your own documents are offered as **suggested** people, each with the evidence ("Printed as father's name on your PAN card").
- Suggestions stay unconfirmed until you accept them — they are never treated as real people automatically.
- Name matching is fuzzy: reordered names, a missing middle name and one-letter OCR slips still match.

---

## Filling forms

### Fill a form (in-app)
A dedicated screen for entering details into a form you're looking at. Type or paste the labels, and it maps them to your stored details. When a field is empty, the app tells you **which document usually carries that detail**.

### System autofill (other apps)
AI Form & Vault registers as an Android autofill service. When another app shows a form, you can tap a suggestion that fills the fields it is confident about.

Deliberate limits:

- Only **shareable** details are ever offered. National identifiers — Aadhaar, passport number, voter ID, driving licence, account number, vehicle registration — are never offered to other apps. PAN is the one exception.
- Password fields are skipped entirely.
- The service ignores forms inside AI Form & Vault itself.
- It only fills fields whose hint or label it can confidently map, and dropdowns are matched to the option that reads the same ("Male"), falling back to a single-letter match ("M").
- You can switch the whole service off in settings.

---

## Expiry reminders

- One local notification per document as it crosses **90, 30, 7 and 0 days** before expiry — each threshold fires once, never repeats.
- Expired documents report how long ago they lapsed.
- Runs as a daily WorkManager job; skipped entirely if reminders are off or notification permission was declined.

---

## Search

On-device search over titles, document types, owner names, notes and every extracted value. It accepts light natural language:

- `sister's aadhaar`
- `ID documents`
- `passport expiring next year`
- `what expires soon`
- `father bank`

Filler words ("find", "show", "my", "the") are ignored, category words map to categories, family words map to people.

---

## Vault management

- **PIN lock** — a 4-digit PIN, stored only as a salted PBKDF2 hash.
- **Biometric unlock** — fingerprint or face as an alternative to the PIN.
- **Encrypted backup** — export the whole vault to a `.aivault` file protected by a passphrase you choose; import merges instead of replacing.
- **Wipe** — erases the vault, all page images, cached files and the encryption key.

---

## Home screen at a glance

- Documents expiring soon, and any already expired.
- Unconfirmed relationship suggestions.
- Recently added documents.
- Quick actions for scanning and filling a form.
