# Build and Release

The app builds with Gradle and ships through GitHub Actions. Every push is tested; only a `v*` tag produces a signed, publishable APK.

---

## Requirements

| Tool | Version | Notes |
|---|---|---|
| JDK | **17** | The CI baseline. 21 and 23 also work locally |
| Android SDK | Platform **36**, Build-Tools **36.0.0** | Installed by the workflow |
| Gradle | 8.14.3 | Use the wrapper — do not install Gradle yourself |

Project toolchain: AGP `8.13.0`, Kotlin `2.2.20`, Compose BOM `2025.09.00`, `minSdk 26`, `compileSdk`/`targetSdk 36`, `applicationId com.aiformvault.ai_form_vault`.

---

## Building locally

```bash
# unit tests (pure JVM — no emulator needed)
./gradlew testDebugUnitTest

# Android lint
./gradlew lintDebug

# debug APK
./gradlew assembleDebug
# -> app/build/outputs/apk/debug/app-debug.apk
```

On PowerShell, `./gradlew` becomes `.\gradlew.bat`, and `JAVA_HOME` must point at a JDK — the default `java` on some machines is newer than AGP accepts:

```powershell
$env:JAVA_HOME = "C:\path\to\jdk-17"
$env:PATH = "$env:JAVA_HOME\bin;$env:PATH"
.\gradlew.bat assembleDebug
```

---

## The pipeline

Workflow: [`.github/workflows/ci-cd.yml`](https://github.com/sanathpedapudi24/ai_form_vault/blob/main/.github/workflows/ci-cd.yml)

| Trigger | Jobs | Result |
|---|---|---|
| Push to `main` / `develop` | `build` | Tests, lint, **debug APK** artifact |
| Pull request | `build` | Same; superseded PR runs are cancelled |
| Tag `v*` | `build` → `release` | **Signed release APK** + GitHub Release |
| Manual dispatch | `build` | Same as a push |

### `build` job

1. Checkout, JDK 17 (Temurin, Gradle cache), Android SDK
2. `sdkmanager --install "platforms;android-36" "build-tools;36.0.0"`
3. Gradle wrapper validation
4. `testDebugUnitTest`
5. `lintDebug` — **advisory**: failures don't block, the HTML report is uploaded as an artifact
6. `assembleDebug` → upload `app-debug` (14-day retention)
7. Upload `lint-report` (7-day retention)

### `release` job

Runs only when the ref starts with `refs/tags/v`, with `permissions: contents: write`.

1. If `RELEASE_KEYSTORE_B64` is absent → emit a warning and skip signing (the tag still passes CI)
2. Checkout, JDK 17, Android SDK, platform/build-tools
3. Decode the base64 secret to `release-keystore.jks` and prove it opens with `keytool -list`
4. Derive tag and version from `GITHUB_REF`
5. `assembleRelease`
6. `apksigner verify --print-certs` — **mandatory**, the build fails if the APK isn't properly signed
7. Publish the asset as `ai-form-vault-<version>.apk` via `softprops/action-gh-release`

---

## Signing

Signing is **opt-in and env-driven**. `app/build.gradle.kts` only creates a release signing config when all four variables are present *and* the keystore file actually exists:

```
RELEASE_STORE_FILE      absolute path to the .jks
RELEASE_STORE_PASSWORD  keystore password
RELEASE_KEY_ALIAS       key alias
RELEASE_KEY_PASSWORD    key password (equals the store password for PKCS12)
```

Without them, `assembleRelease` still works — it just produces an unsigned APK, and debug builds/lint/tests are unaffected.

### Repository secrets — configured

All four are set on the repository, so tags now publish real signed releases:

| Secret | Holds |
|---|---|
| `RELEASE_KEYSTORE_B64` | Base64 of `release-keystore.jks` |
| `RELEASE_STORE_PASSWORD` | Keystore password |
| `RELEASE_KEY_ALIAS` | `ai-form-vault` |
| `RELEASE_KEY_PASSWORD` | Key password |

The keystore and its password file are **not** in the repository (git-ignored) and must never be committed.

### The signing key is permanent

The publish certificate's SHA-256 is:

```
F4:62:58:40:79:8E:1E:9C:D1:D1:AE:14:BE:6B:FE:1D:70:E9:2C:BC:57:0D:75:E0:86:EC:8A:67:25:46:6B:90
```

Android only installs an update over an existing app when the signing certificate matches. **If this keystore is lost, an update cannot be shipped under `com.aiformvault.ai_form_vault`** — the only options would be a new application ID and a new listing. Keep an offline backup of the keystore and its passwords.

---

## Cutting a release

1. Bump both values in `app/build.gradle.kts`:

   ```kotlin
   versionCode = 17        // must increase on every release
   versionName = "4.1.2"   // must match the tag without the leading v
   ```

2. Commit and push:

   ```bash
   git commit -am "release: 4.1.2"
   git push origin main
   ```

3. Tag and push the tag:

   ```bash
   git tag -a v4.1.2 -m "AI Form & Vault 4.1.2"
   git push origin v4.1.2
   ```

4. Watch the run. `build` must pass before `release` starts. On success the release page gets `ai-form-vault-4.1.2.apk`.

If `versionName` and the tag disagree, the tag still wins for the asset name — but keep them aligned or the release page and the installed app will advertise different versions.

---

## Verifying a published APK

```bash
apksigner verify --print-certs ai-form-vault-4.1.2.apk
aapt2 dump badging ai-form-vault-4.1.2.apk | head -1
```

Expect the certificate SHA-256 above and `versionCode`/`versionName` matching the release.

---

## History: why the pipeline used to fail

Worth recording, because these were not build bugs:

| Symptom | Cause | Fix |
|---|---|---|
| `Failed to find package 'tools'` → `sdkmanager` exit 1 | `android-actions/setup-android@v3` installs the legacy `tools` package, which Google removed from the SDK repository | Moved to `@v4` (defaults to `platform-tools`) and install the platform/build-tools explicitly |
| Run fails in 0 s, "workflow file issue" | `secrets` is not available in a job-level `if` | Job-level `if` uses only `github.ref`; secrets are read via job `env` and checked in step-level `if`s |
| `release` never ran | The CI job was skipped on tags, and `release` needs it | The build job runs on tags too |
| Release step 403 | Default `GITHUB_TOKEN` is read-only | `permissions: contents: write` on the release job only |
| Release published but unsigned | Signing config was applied with empty env vars | Signing is applied only when all four vars exist and the keystore exists |

More detail in [`CI_CD_SETUP.md`](https://github.com/sanathpedapudi24/ai_form_vault/blob/main/CI_CD_SETUP.md).
