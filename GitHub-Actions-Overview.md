# GitHub Actions Overview (trezor/trezor-suite)

This page lists the most useful workflows you may want to trigger manually or check regularly (builds, E2E tests, scheduled jobs, automation).

> Click on the Badge to see the overview of all runs.

---

## Build & Release

| Workflow | Status / Runs | Description | Workflow file |
| --- | --- | --- | --- |
| **[🖥️ Suite desktop build](https://github.com/trezor/trezor-suite/actions/workflows/build-desktop-apps.yml)** | [![Build desktop apps](https://github.com/trezor/trezor-suite/actions/workflows/build-desktop-apps.yml/badge.svg?branch=develop)](https://github.com/trezor/trezor-suite/actions/workflows/build-desktop-apps.yml) | Builds the Suite desktop (Electron) apps for Windows/macOS/Linux. | [.github/workflows/build-desktop-apps.yml](https://github.com/trezor/trezor-suite/blob/develop/.github/workflows/build-desktop-apps.yml) |
| **[📱 Suite native adhoc build](https://github.com/trezor/trezor-suite/actions/workflows/build-suite-native-adhoc.yml)** | [![Build suite native adhoc](https://github.com/trezor/trezor-suite/actions/workflows/build-suite-native-adhoc.yml/badge.svg?branch=develop)](https://github.com/trezor/trezor-suite/actions/workflows/build-suite-native-adhoc.yml) | Builds adhoc APK/IPA bundles for Suite Native. | [.github/workflows/build-suite-native-adhoc.yml](https://github.com/trezor/trezor-suite/blob/develop/.github/workflows/build-suite-native-preview.yml) |
| **[📱 Suite native production release](https://github.com/trezor/trezor-suite/actions/workflows/release-suite-native-production.yml)** | [![Release suite native production](https://github.com/trezor/trezor-suite/actions/workflows/release-suite-native-production.yml/badge.svg?branch=develop)](https://github.com/trezor/trezor-suite/actions/workflows/release-suite-native-production.yml) | Production release pipeline for Suite Native (Android/iOS). | [.github/workflows/release-suite-native-production.yml](https://github.com/trezor/trezor-suite/blob/develop/.github/workflows/release-suite-native-production.yml) |

---

## E2E & Integration Tests

| Workflow | Status / Runs | Description | Workflow file |
| --- | --- | --- | --- |
| **[🖥️ Desktop E2E tests](https://github.com/trezor/trezor-suite/actions/workflows/test-suite-desktop-e2e.yml)** | [![Desktop e2e](https://github.com/trezor/trezor-suite/actions/workflows/test-suite-desktop-e2e.yml/badge.svg?branch=develop)](https://github.com/trezor/trezor-suite/actions/workflows/test-suite-desktop-e2e.yml) | End-to-end tests for the desktop app using the emulator (trezor-user-env). | [.github/workflows/test-suite-desktop-e2e.yml](https://github.com/trezor/trezor-suite/blob/develop/.github/workflows/test-suite-desktop-e2e.yml) |
| **[📱 Suite Native Android E2E tests](https://github.com/trezor/trezor-suite/actions/workflows/test-suite-native-e2e-android.yml)** | [![Native e2e Android](https://github.com/trezor/trezor-suite/actions/workflows/test-suite-native-e2e-android.yml/badge.svg?branch=develop)](https://github.com/trezor/trezor-suite/actions/workflows/test-suite-native-e2e-android.yml) | Android E2E tests for Suite Native. | [.github/workflows/test-suite-native-e2e-android.yml](https://github.com/trezor/trezor-suite/blob/develop/.github/workflows/test-suite-native-e2e-android.yml) |
| **[📱 Suite Native iOS E2E tests](https://github.com/trezor/trezor-suite/actions/workflows/test-suite-native-e2e-ios.yml)** | [![Native e2e Android](https://github.com/trezor/trezor-suite/actions/workflows/test-suite-native-e2e-ios.yml/badge.svg?branch=develop)](https://github.com/trezor/trezor-suite/actions/workflows/test-suite-native-e2e-ios.yml) | iOS E2E tests for Suite Native. | [.github/workflows/test-suite-native-e2e-ios.yml](https://github.com/trezor/trezor-suite/blob/develop/.github/workflows/test-suite-native-e2e-ios.yml) |
| **[🔌 Connect tests](https://github.com/trezor/trezor-suite/actions/workflows/test-connect.yml)** | [![Connect tests](https://github.com/trezor/trezor-suite/actions/workflows/test-connect.yml/badge.svg?branch=develop)](https://github.com/trezor/trezor-suite/actions/workflows/test-connect.yml) | Tests for @trezor/connect. | [.github/workflows/test-connect.yml](https://github.com/trezor/trezor-suite/blob/develop/.github/workflows/test-connect.yml) |
| **[🔌 Connect popup E2E](https://github.com/trezor/trezor-suite/actions/workflows/test-connect-popup.yml)** | [![Connect popup e2e](https://github.com/trezor/trezor-suite/actions/workflows/test-connect-popup.yml/badge.svg?branch=develop)](https://github.com/trezor/trezor-suite/actions/workflows/test-connect-popup.yml) | End-to-end tests for the connect popup UI. | [.github/workflows/test-connect-popup.yml](https://github.com/trezor/trezor-suite/blob/develop/.github/workflows/test-connect-popup.yml) |
| **[🔗 Blockchain Link E2E (scheduled)](https://github.com/trezor/trezor-suite/actions/workflows/test-blockchain-link.yml)** | [![Blockchain-link e2e](https://github.com/trezor/trezor-suite/actions/workflows/test-blockchain-link.yml/badge.svg?branch=develop)](https://github.com/trezor/trezor-suite/actions/workflows/test-blockchain-link.yml) | Nightly E2E tests for blockchain-link. | [.github/workflows/test-blockchain-link.yml](https://github.com/trezor/trezor-suite/blob/develop/.github/workflows/test-blockchain-link.yml) |

---

## Bots & Automation

| Workflow | Status / Runs | Description | Workflow file |
| --- | --- | --- | --- |
| **[🌐 Crowdin translations sync](https://github.com/trezor/trezor-suite/actions/workflows/bot-crowdin-sync.yml)** | [![Crowdin translations update](https://github.com/trezor/trezor-suite/actions/workflows/bot-crowdin-sync.yml/badge.svg?branch=develop)](https://github.com/trezor/trezor-suite/actions/workflows/bot-crowdin-sync.yml) | Manual sync of translations from Crowdin (creates PR). | [.github/workflows/bot-crowdin-sync.yml](https://github.com/trezor/trezor-suite/blob/develop/.github/workflows/bot-crowdin-sync.yml) |
| **[🧅 Update Tor binary](https://github.com/trezor/trezor-suite/actions/workflows/update-tor.yml)** | [![Update Tor binary](https://github.com/trezor/trezor-suite/actions/workflows/update-tor.yml/badge.svg?branch=develop)](https://github.com/trezor/trezor-suite/actions/workflows/update-tor.yml) | Updates the bundled Tor binary. | [.github/workflows/update-tor.yml](https://github.com/trezor/trezor-suite/blob/develop/.github/workflows/update-tor.yml) |

---

## Connect Release Workflows

| Workflow | Status / Runs | Description | Workflow file |
| --- | --- | --- | --- |
| **[🔌 Connect NPM release](https://github.com/trezor/trezor-suite/actions/workflows/release-connect-npm.yml)** | [![Release connect NPM](https://github.com/trezor/trezor-suite/actions/workflows/release-connect-npm.yml/badge.svg?branch=develop)](https://github.com/trezor/trezor-suite/actions/workflows/release-connect-npm.yml) | Publishes @trezor/connect packages to npm. | [.github/workflows/release-connect-npm.yml](https://github.com/trezor/trezor-suite/blob/develop/.github/workflows/release-connect-npm.yml) |
| **[🔌 Connect version bump](https://github.com/trezor/trezor-suite/actions/workflows/release-connect-bump-versions.yml)** | [![Connect bump versions](https://github.com/trezor/trezor-suite/actions/workflows/release-connect-bump-versions.yml/badge.svg?branch=develop)](https://github.com/trezor/trezor-suite/actions/workflows/release-connect-bump-versions.yml) | Bumps versions for connect packages. | [.github/workflows/release-connect-bump-versions.yml](https://github.com/trezor/trezor-suite/blob/develop/.github/workflows/release-connect-bump-versions.yml) |
| **[🔌 Connect v9 production release](https://github.com/trezor/trezor-suite/actions/workflows/release-connect-v9-production.yml)** | [![Connect v9 production](https://github.com/trezor/trezor-suite/actions/workflows/release-connect-v9-production.yml/badge.svg?branch=develop)](https://github.com/trezor/trezor-suite/actions/workflows/release-connect-v9-production.yml) | Production release pipeline for connect v9. | [.github/workflows/release-connect-v9-production.yml](https://github.com/trezor/trezor-suite/blob/develop/.github/workflows/release-connect-v9-production.yml) |
| **[🔌 Connect v9 rollback](https://github.com/trezor/trezor-suite/actions/workflows/release-connect-v9-rollback.yml)** | [![Connect v9 rollback](https://github.com/trezor/trezor-suite/actions/workflows/release-connect-v9-rollback.yml/badge.svg?branch=develop)](https://github.com/trezor/trezor-suite/actions/workflows/release-connect-v9-rollback.yml) | Rollback pipeline for connect v9 releases. | [.github/workflows/release-connect-v9-rollback.yml](https://github.com/trezor/trezor-suite/blob/develop/.github/workflows/release-connect-v9-rollback.yml) |