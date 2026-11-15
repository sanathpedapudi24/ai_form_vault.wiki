# Troubleshooting

Organised by where the problem shows up: building, CI, or using the app.

---

## Building locally

| Symptom | Cause | Fix |
|---|---|---|
| `Unsupported class file major version` or AGP rejecting the JDK | The default `java` is newer than AGP accepts (e.g. JDK 23) | Point `JAVA_HOME` at **JDK 17** and put its `bin` first on `PATH` |
| `SDK location not found` | No `local.properties` and no `ANDROID_HOME` | Set `ANDROID_HOME`, or create `local.properties` with `sdk.dir=C\:\\path\\to\\sdk` |
| `Failed to find target with hash string 'android-36'` | Platform 36 not installed | `sdkmanager "platforms;android-36" "build-tools;36.0.0"` |
| `Unresolved reference` in a UI file | Compose imports are easy to leave out after moving code | Check the import list; `LocalActivity` lives in `androidx.activity.compose` |
| Out of memory during a build | Default Gradle heap | Raise `org.gradle.jvmargs` in `gradle.properties` (currently 4 GB) |
| `./gradlew` not recognised on Windows | PowerShell | Use `.\gradlew.bat` |
| `&&` is not a valid statement separator | PowerShell 5.1 | Use `;` or separate commands |

Gradle daemon weirdness after a JDK or AGP change:

```bash
./gradlew --stop
```

---

## CI / GitHub Actions

| Symptom | Cause | Fix |
|---|---|---|
| `Failed to find package 'tools'` → `sdkmanager` exit 1 | Old `setup-android@v3`, which installs the removed legacy `tools` package | Use `android-actions/setup-android@v4` |
| Run fails in 0 s, "workflow file issue" | `secrets` used in a **job-level** `if` — not allowed | Read secrets into job `env`, test them in step-level `if` |
| Release job skipped on a tag | Build job didn't run, or the ref isn't `refs/tags/v*` | Build job must run on tags; tags must start with `v` |
| Release step 403 | `GITHUB_TOKEN` is read-only by default | `permissions: contents: write` on the release job |
| Tag builds but publishes nothing | `RELEASE_KEYSTORE_B64` missing → job emits a warning and skips | Add the four `RELEASE_*` secrets |
| `keytool -list` fails in the release job | The base64 secret is corrupt or truncated | Re-encode the original keystore, `base64 -w0`, no line breaks |
| `apksigner verify` fails | Wrong store/key password, or the APK was left unsigned | Passwords in the secrets must match the keystore; PKCS12 forces key password = store password |
| `Node.js 20 is deprecated` warnings | Older action majors | Cosmetic on current runners; upgrade action majors when convenient |

Check a specific failure with:

```bash
gh run list --limit 10
gh run view <run-id> --log-failed
```

---

## Using the app

### "It didn't read my document correctly"

Expected sometimes — extraction is heuristic, not a model. The review screen exists exactly for this: correct any field before saving. Things that reliably help:

- Photograph flat, in even light, without shadow across the text.
- Avoid flash glare on laminated cards — the binarisation pass helps, but a clean capture helps more.
- Fill the frame; small text at 3000 px is near the limit.
- For PDFs, only the first 5 pages are read.

If a field is consistently missed, that's worth an issue with a **redacted** sample.

### Autofill doesn't offer anything

- Check the autofill service is enabled: **Settings → System → Languages & input → Autofill service** → *AI Form & Vault*.
- The toggle inside the app must be on.
- The field must have a recognisable hint or label. Fields named `field1` won't match — that's the safety fence, not a bug.
- National ID numbers are never offered; PAN is the exception.
- Password fields are deliberately skipped.

### No expiry notification

- Notification permission must be granted (Android 13+). If it was declined, reminders are skipped silently.
- Reminders must be enabled in the app.
- Notifications fire only at 90, 30, 7 and 0 days, once each — there is no daily nag.

### Forgot the PIN

There is no recovery. The last resort is **wipe**, which deletes the vault and the encryption key. This is why the encrypted backup exists — export one before you need it.

### Restored a backup, but I got two "Me" entries

A restore merges, and a restored self is folded into the existing self. If you see duplicates, the vault was imported into a profile that already had a differently-named self; open **Profile → Relationships** and remove the stale entry.

### Uninstalled and reinstalled — data gone

Expected. Uninstalling removes the Android Keystore entry, so the encryption key is destroyed. Import a `.aivault` backup to recover.

### App won't install over the old version

The signing certificate differs — usually because the installed copy came from a different build (a debug APK, or the older Flutter app). Uninstall the existing app first, then install. Data will be lost unless backed up.

---

## Getting help

[Open an issue](https://github.com/sanathpedapudi24/ai_form_vault/issues). For OCR problems, describe the document type and what was mis-read — **do not attach real identity documents**. Redact or use synthetic samples.
