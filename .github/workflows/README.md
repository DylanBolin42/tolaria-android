# CI/CD Setup

This repository now targets the Expo/React Native Android application only. Desktop Tauri build and release workflows have been removed.

## Workflows

### `android-apk.yml`

Builds an `arm64-v8a` release APK on an x86_64 Ubuntu runner. It can be started manually from the Actions tab or triggered by pushing a `v*` tag. Each run:

1. Installs Java, Node.js, pnpm, Android SDK, Build Tools, and NDK.
2. Installs JavaScript dependencies with the pnpm 10 lockfile-compatible toolchain.
3. Builds `apps/mobile/android` with Gradle.
4. Creates an ephemeral self-signed keystore for the CI run.
5. Verifies and uploads `tolaria-arm64.apk` as an Actions artifact.
6. Publishes the APK and SHA-256 checksum to a GitHub Release for tag runs.

The CI keystore is intentionally temporary. APKs produced this way are suitable for sideloading and testing, but they are not Play Store production signing credentials. Set the optional `APK_KEYSTORE_PASSWORD` secret if a stable CI password is desired; otherwise the workflow uses an ephemeral default.

### Other retained workflows

- `auto-update-prs.yml` keeps pull-request branches current.
- `deploy-docs.yml` and `deploy-stable-pages.yml` publish documentation and project pages.

These workflows do not build desktop applications.

## Local Android build

```bash
pnpm install
pnpm --filter @tolaria/mobile exec expo prebuild --platform android --no-install
cd apps/mobile/android
./gradlew assembleRelease -PreactNativeArchitectures=arm64-v8a
```

The unsigned release output is written to `apps/mobile/android/app/build/outputs/apk/release/app-release.apk`. For a locally signed testing build, use `apksigner` with a keystore that you control.

## Workflow triggers

- Android APK: manual `workflow_dispatch` or tags matching `v*`.
- Documentation: changes to the documentation workflow paths and manual dispatch, as defined in each workflow.
- Pull-request maintenance: pull requests, as defined in `auto-update-prs.yml`.
