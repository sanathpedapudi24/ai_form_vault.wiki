# Privacy and Security

The design assumption is that a vault of identity documents is the most sensitive data a person keeps on a phone. So the app is built so that losing the phone, or handing it to someone, is not the same as losing the documents.

---

## The core promise

**Nothing leaves the device.**

- The app does **not** request the `INTERNET` permission. It cannot make a network request even if a future change tried to.
- No account, no sign-in, no sync, no analytics, no crash reporting, no ads.
- OCR is ML Kit's **on-device** text recognition, not a cloud API.
- The document scanner is Google's on-device scanner.
- Search, matching and autofill are local functions over local data.

You can verify the first point yourself in [`AndroidManifest.xml`](https://github.com/sanathpedapudi24/ai_form_vault/blob/main/app/src/main/AndroidManifest.xml).

---

## Encryption at rest

| Item | Protection |
|---|---|
| Vault metadata (Room database on SQLCipher, `vault.db`) | AES-256, key in the Android Keystore (alias `vault`) wrapping a random database key |
| Page images (`img/<id>_<page>.bin`) | Same key, same cipher |
| Backup files (`.aivault`) | AES-256-GCM with a key derived from your passphrase |

- The vault key is generated inside the hardware-backed `AndroidKeyStore` and never leaves it. On devices with a TEE or Secure Element it is not extractable. The vault metadata itself is now a Room database whose SQLite engine is wrapped in SQLCipher with that key (Room 2 + `net.zetetic:sqlcipher-android`), replacing the earlier single encrypted JSON file; a one-time migration imported the JSON into the database and retired it as `vault.bin.migrated`.
- Every write uses a fresh IV, so identical plaintext never produces identical ciphertext.
- Writes are atomic (Room transactions / temp file + rename), so an interrupted write cannot corrupt the vault or silently truncate a page.
- **Wipe** deletes the files *and* the keystore entry. Without the key, any recovered ciphertext is undecryptable.

### Backup passphrase

`.aivault` files use **PBKDF2-HMAC-SHA256 at 210,000 iterations** to stretch your passphrase into a 256-bit key, with a random 16-byte salt per export. The file begins with an 8-byte magic header so a wrong file is rejected before any crypto is attempted, and a wrong passphrase is reported as such.

A backup file is therefore only as safe as its passphrase — it is encrypted, but it is also portable, so treat it like a password-protected archive and store it accordingly.

---

## Lock

| | |
|---|---|
| PIN | 4 digits |
| Storage | Salted **PBKDF2-HMAC-SHA256, 120,000 iterations**, 256-bit, constant-time comparison |
| Wrong guesses | After 5 failures, a cooldown of 30 s that doubles per further failure, capped at 5 minutes |
| Biometric | Optional, via AndroidX Biometric |

The PIN itself is never stored, only its salted hash. The escalating cooldown is what makes a 10,000-combination space impractical to brute-force by hand: sustained guessing degrades to a few attempts per five minutes.

There is no "recover my PIN" path — because there is no account and no server to recover through. The documented last resort is **wipe**, which destroys the key and therefore the data. That is a deliberate trade-off, and the reason the encrypted backup exists.

---

## What autofill will and will not share

Autofill is the one feature where your data leaves the app's own UI and enters another app's form, so it is fenced tightly.

**Never offered to other apps:**

- Aadhaar number
- Passport number
- Voter ID (EPIC)
- Driving licence number
- Account number
- Vehicle registration
- Roll number and expiry dates

**May be offered:** name, date of birth, gender, parents'/spouse's name, phone, email, address, PIN code, nationality, blood group, bank name, branch, IFSC — and **PAN**, which is flagged sensitive (masked in the UI) but shareable, because Indian forms routinely require it.

Further limits, enforced in `Services.kt`:

- **Password fields are skipped** — the service never fills a credential field.
- Forms inside AI Form & Vault are ignored.
- Only fields with a recognised autofill hint or a confidently matched label are filled; nothing is guessed into a nearby box.
- Fill is always an explicit tap on a suggestion — never automatic.
- The entire service can be switched off in settings; the toggle is checked on every fill request.
- No logging of field contents.

Users who want maximum conservatism can simply leave autofill off and use the in-app *Fill a form* screen instead, which never exposes data to another app.

---

## What is masked

Fields flagged `sensitive` are displayed with everything but the last four characters replaced (`••••••••0124`), so a shoulder-surfer or a screenshot doesn't expose the number. This applies to Aadhaar, PAN, passport, voter ID, DL, account number, vehicle registration.

---

## Permissions requested

| Permission | Purpose | If denied |
|---|---|---|
| `POST_NOTIFICATIONS` | Expiry reminders | Reminders are silently skipped; nothing else breaks |
| `USE_BIOMETRIC` | Unlock with fingerprint/face | PIN unlock still works |

No camera permission: capture goes through Google's document scanner and the system photo/PDF picker, which handle their own permissions.

---

## Honest limitations

Documented rather than hidden:

- The **PIN is only 4 digits**. The cooldown is what defends it. Someone with the unlocked device and unlimited patience can still try.
- **A rooted or compromised device** can defeat app-level protections; no app can promise otherwise.
- **Backups are portable.** An exported `.aivault` plus its passphrase is enough to read the vault on another device — by design, but it means the passphrase must be strong.
- The whole vault is held in memory while unlocked, so an attacker with memory access on a compromised device could read it.
- Uninstalling the app deletes the keystore key, so an uninstall **is** a wipe unless you exported a backup first.

---

## Reporting a problem

Open an issue at [github.com/sanathpedapudi24/ai_form_vault/issues](https://github.com/sanathpedapudi24/ai_form_vault/issues). Please do not attach real identity documents to a public issue — redact or use synthetic samples.
