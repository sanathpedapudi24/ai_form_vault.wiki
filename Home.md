# AI Form & Vault

An offline Android app that keeps your ID documents in one encrypted place, reads the details off them with on-device OCR, and types those details into forms for you.

No account. No server. No upload. Everything — extraction, storage, search, autofill — happens on the phone.

---

## Current status

| | |
|---|---|
| **Latest release** | [v4.1.1](https://github.com/sanathpedapudi24/ai_form_vault/releases/latest) — `ai-form-vault-4.1.1.apk` |
| **Version** | `4.1.1` (`versionCode` 16) |
| **Platform** | Android 8.0+ (API 26), targeting API 36 |
| **Built with** | Kotlin 2.2.20 · Jetpack Compose · AGP 8.13.0 · Gradle 8.14.3 · JDK 17 |
| **CI** | GitHub Actions — tests, lint, debug APK on every push; signed APK + GitHub Release on every `v*` tag |
| **Tests** | 30 JVM unit tests, all passing |

> The 4.x line is a ground-up Kotlin/Compose rebuild. The earlier 1.x–2.4.x releases on this repo were a different (Flutter) codebase.

---

## What it does

1. **Scan or import** a document — camera, Google's on-device document scanner, an image, or a PDF.
2. **OCR reads it** on-device and pulls out typed details — name, date of birth, document number, address and so on.
3. **You review and correct** the values before anything is saved. Nothing is committed automatically.
4. **Everything is encrypted** at rest with a hardware-backed key.
5. **Fill forms later** — either through your own "Fill a form" screen, or via Android's system autofill when another app asks for your details.

---

## Where to go next

| Page | What's in it |
|---|---|
| [Features](Features) | Every capability, document type and shortcut, in plain language |
| [Architecture](Architecture) | Package layout, data model, storage and crypto design |
| [OCR Pipeline](OCR-Pipeline) | How extraction works, and what it looks for per document |
| [Privacy and Security](Privacy-and-Security) | What is stored, where, how it's encrypted, what is never shared |
| [Build and Release](Build-and-Release) | Building locally, the CI/CD pipeline, signing, cutting a release |
| [Roadmap](Roadmap) | What shipped, what's next |
| [Troubleshooting](Troubleshooting) | Build failures, CI failures, app behaviour questions |

---

## Install

1. Open the [latest release](https://github.com/sanathpedapudi24/ai_form_vault/releases/latest).
2. Download `ai-form-vault-<version>.apk`.
3. Allow installs from unknown sources when Android asks.
4. Open the APK to install.

Releases are signed with a fixed release key. Certificate SHA-256:

```
F4:62:58:40:79:8E:1E:9C:D1:D1:AE:14:BE:6B:FE:1D:70:E9:2C:BC:57:0D:75:E0:86:EC:8A:67:25:46:6B:90
```

Updates only install over an existing copy when that certificate matches, so this key must never change.

---

## Repository

- Source: [sanathpedapudi24/ai_form_vault](https://github.com/sanathpedapudi24/ai_form_vault)
- CI/CD setup notes: [`CI_CD_SETUP.md`](https://github.com/sanathpedapudi24/ai_form_vault/blob/main/CI_CD_SETUP.md)
- OCR evaluation work: [`OCR_EVALUATION_README.md`](https://github.com/sanathpedapudi24/ai_form_vault/blob/main/OCR_EVALUATION_README.md)
