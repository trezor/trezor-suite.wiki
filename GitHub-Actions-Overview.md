# GitHub Actions Overview (trezor/trezor-suite)

This page lists the most useful workflows you may want to trigger manually or check regularly (builds, E2E tests, scheduled jobs, automation).

> Click on the Badge to see the overview of all runs.

---

## Build & Release

| Workflow | Status / Runs  | Workflow file |
| --- | --- | --- |
| **[🖥️ Suite desktop build](https://github.com/trezor/trezor-suite/actions/workflows/build-desktop-apps.yml)** | [![Build desktop apps](https://github.com/trezor/trezor-suite/actions/workflows/build-desktop-apps.yml/badge.svg?branch=develop)](https://github.com/trezor/trezor-suite/actions/workflows/build-desktop-apps.yml?query=branch%3Adevelop) | [.github/workflows/build-desktop-apps.yml](https://github.com/trezor/trezor-suite/blob/develop/.github/workflows/build-desktop-apps.yml) |
| **[🖥️ Suite web dev build](https://github.com/trezor/trezor-suite/actions/workflows/build-suite-web.yml)** | [![Build desktop apps](https://github.com/trezor/trezor-suite/actions/workflows/build-suite-web.yml/badge.svg?branch=develop)](https://github.com/trezor/trezor-suite/actions/workflows/build-suite-web.yml?query=branch%3Adevelop) | [.github/workflows/build-suite-web.yml](https://github.com/trezor/trezor-suite/blob/develop/.github/workflows/build-suite-web.yml) |
| **[📱 Suite native develop build](https://github.com/trezor/trezor-suite/actions/workflows/release-suite-native-develop.yml)** | [![Build suite native develop](https://github.com/trezor/trezor-suite/actions/workflows/release-suite-native-develop.yml/badge.svg)](https://github.com/trezor/trezor-suite/actions/workflows/release-suite-native-develop.yml) | [.github/workflows/release-suite-native-develop.yml](https://github.com/trezor/trezor-suite/blob/develop/.github/workflows/release-suite-native-develop.yml) |
| **[📱 Suite native adhoc build](https://github.com/trezor/trezor-suite/actions/workflows/build-suite-native-adhoc.yml)** | [![Build suite native adhoc](https://github.com/trezor/trezor-suite/actions/workflows/build-suite-native-adhoc.yml/badge.svg)](https://github.com/trezor/trezor-suite/actions/workflows/build-suite-native-adhoc.yml) | [.github/workflows/build-suite-native-adhoc.yml](https://github.com/trezor/trezor-suite/blob/develop/.github/workflows/build-suite-native-adhoc.yml) |
| **[📱 Suite native production release](https://github.com/trezor/trezor-suite/actions/workflows/release-suite-native-production.yml)** | [![Release suite native production](https://github.com/trezor/trezor-suite/actions/workflows/release-suite-native-production.yml/badge.svg)](https://github.com/trezor/trezor-suite/actions/workflows/release-suite-native-production.yml) | [.github/workflows/release-suite-native-production.yml](https://github.com/trezor/trezor-suite/blob/develop/.github/workflows/release-suite-native-production.yml) |

---

## E2E & Integration Tests

| Workflow | Status / Runs  | Workflow file |
| --- | --- | --- |
| **[🖥️ Nightly Suite Desktop e2e tests](https://github.com/trezor/trezor-suite/actions/workflows/test-suite-desktop-e2e-nightly.yml)** | [![Desktop e2e](https://github.com/trezor/trezor-suite/actions/workflows/test-suite-desktop-e2e-nightly.yml/badge.svg?branch=develop)](https://github.com/trezor/trezor-suite/actions/workflows/test-suite-desktop-e2e-nightly.yml?query=branch%3Adevelop) |  [.github/workflows/test-suite-desktop-e2e-nightly.yml](https://github.com/trezor/trezor-suite/blob/develop/.github/workflows/test-suite-desktop-e2e-nightly.yml) |
| **[🖥️ PR Suite Desktop e2e tests](https://github.com/trezor/trezor-suite/actions/workflows/test-suite-desktop-e2e-pr.yml)** | [![Desktop e2e](https://github.com/trezor/trezor-suite/actions/workflows/test-suite-desktop-e2e-pr.yml/badge.svg)](https://github.com/trezor/trezor-suite/actions/workflows/test-suite-desktop-e2e-pr.yml) \* |  [.github/workflows/test-suite-desktop-e2e-pr.yml](https://github.com/trezor/trezor-suite/blob/develop/.github/workflows/test-suite-desktop-e2e-pr.yml) |
| **[🖥️ PR Suite Web e2e tests](https://github.com/trezor/trezor-suite/actions/workflows/test-suite-web-e2e-pr.yml)** | [![Desktop e2e](https://github.com/trezor/trezor-suite/actions/workflows/test-suite-web-e2e-pr.yml/badge.svg)](https://github.com/trezor/trezor-suite/actions/workflows/test-suite-web-e2e-pr.yml) \* |  [.github/workflows/test-suite-web-e2e-pr.yml](https://github.com/trezor/trezor-suite/blob/develop/.github/workflows/test-suite-web-e2e-pr.yml) |
| **[📱 Suite Native Android E2E tests](https://github.com/trezor/trezor-suite/actions/workflows/test-suite-native-e2e-android.yml)** | [![Native e2e Android](https://github.com/trezor/trezor-suite/actions/workflows/test-suite-native-e2e-android.yml/badge.svg?branch=develop)](https://github.com/trezor/trezor-suite/actions/workflows/test-suite-native-e2e-android.yml?query=branch%3Adevelop) |   [.github/workflows/test-suite-native-e2e-android.yml](https://github.com/trezor/trezor-suite/blob/develop/.github/workflows/test-suite-native-e2e-android.yml) |
| **[📱 Suite Native iOS E2E tests](https://github.com/trezor/trezor-suite/actions/workflows/test-suite-native-e2e-ios.yml)** | [![Native e2e Android](https://github.com/trezor/trezor-suite/actions/workflows/test-suite-native-e2e-ios.yml/badge.svg?branch=develop)](https://github.com/trezor/trezor-suite/actions/workflows/test-suite-native-e2e-ios.yml) | [.github/workflows/test-suite-native-e2e-ios.yml](https://github.com/trezor/trezor-suite/blob/develop/.github/workflows/test-suite-native-e2e-ios.yml) |
| **[🔌 Connect tests](https://github.com/trezor/trezor-suite/actions/workflows/test-connect.yml)** | [![Connect tests](https://github.com/trezor/trezor-suite/actions/workflows/test-connect.yml/badge.svg?branch=develop)](https://github.com/trezor/trezor-suite/actions/workflows/test-connect.yml?query=branch%3Adevelop) | [.github/workflows/test-connect.yml](https://github.com/trezor/trezor-suite/blob/develop/.github/workflows/test-connect.yml) |
| **[🔌 Connect popup E2E](https://github.com/trezor/trezor-suite/actions/workflows/test-connect-popup.yml)** | [![Connect popup e2e](https://github.com/trezor/trezor-suite/actions/workflows/test-connect-popup.yml/badge.svg?branch=develop)](https://github.com/trezor/trezor-suite/actions/workflows/test-connect-popup.yml?query=branch%3Adevelop) | [.github/workflows/test-connect-popup.yml](https://github.com/trezor/trezor-suite/blob/develop/.github/workflows/test-connect-popup.yml) |
| **[🔗 Blockchain Link E2E (scheduled)](https://github.com/trezor/trezor-suite/actions/workflows/test-blockchain-link.yml)** | [![Blockchain-link e2e](https://github.com/trezor/trezor-suite/actions/workflows/test-blockchain-link.yml/badge.svg?branch=develop)](https://github.com/trezor/trezor-suite/actions/workflows/test-blockchain-link.yml) |  [.github/workflows/test-blockchain-link.yml](https://github.com/trezor/trezor-suite/blob/develop/.github/workflows/test-blockchain-link.yml) |
| **[🌒 Nightly unit & integration tests](https://github.com/trezor/trezor-suite/actions/workflows/test-misc.yml)** | [![Blockchain-link e2e](https://github.com/trezor/trezor-suite/actions/workflows/test-misc.yml/badge.svg?branch=develop)](https://github.com/trezor/trezor-suite/actions/workflows/test-misc.yml) | [.github/workflows/test-misc.yml](https://github.com/trezor/trezor-suite/blob/develop/.github/workflows/test-misc.yml) |
| **[🌐 URL test](https://github.com/trezor/trezor-suite/actions/workflows/test-urls.yml)** | [![Blockchain-link e2e](https://github.com/trezor/trezor-suite/actions/workflows/test-urls.yml/badge.svg?branch=develop)](https://github.com/trezor/trezor-suite/actions/workflows/test-urls.yml) | [.github/workflows/test-urls.yml](https://github.com/trezor/trezor-suite/blob/develop/.github/workflows/test-urls.yml) |

---

## Bots & Automation

| Workflow | Status / Runs  | Workflow file |
| --- | --- | --- |
| **[🌐 Crowdin translations sync](https://github.com/trezor/trezor-suite/actions/workflows/bot-crowdin-sync.yml)** | [![Crowdin translations update](https://github.com/trezor/trezor-suite/actions/workflows/bot-crowdin-sync.yml/badge.svg?branch=develop)](https://github.com/trezor/trezor-suite/actions/workflows/bot-crowdin-sync.yml?query=branch%3Adevelop) |   [.github/workflows/bot-crowdin-sync.yml](https://github.com/trezor/trezor-suite/blob/develop/.github/workflows/bot-crowdin-sync.yml) |
| **[🧅 Update Tor binary](https://github.com/trezor/trezor-suite/actions/workflows/update-tor.yml)** | [![Update Tor binary](https://github.com/trezor/trezor-suite/actions/workflows/update-tor.yml/badge.svg?branch=develop)](https://github.com/trezor/trezor-suite/actions/workflows/update-tor.yml?query=branch%3Adevelop) |  [.github/workflows/update-tor.yml](https://github.com/trezor/trezor-suite/blob/develop/.github/workflows/update-tor.yml) |

---

## Connect Release Workflows

| Workflow | Status / Runs  | Workflow file |
| --- | --- | --- |
| **[🔌 Connect NPM release](https://github.com/trezor/trezor-suite/actions/workflows/release-connect-npm.yml)** | [![Release connect NPM](https://github.com/trezor/trezor-suite/actions/workflows/release-connect-npm.yml/badge.svg)](https://github.com/trezor/trezor-suite/actions/workflows/release-connect-npm.yml) |  [.github/workflows/release-connect-npm.yml](https://github.com/trezor/trezor-suite/blob/develop/.github/workflows/release-connect-npm.yml) |
| **[🔌 Connect version bump](https://github.com/trezor/trezor-suite/actions/workflows/release-connect-bump-versions.yml)** | [![Connect bump versions](https://github.com/trezor/trezor-suite/actions/workflows/release-connect-bump-versions.yml/badge.svg?branch=develop)](https://github.com/trezor/trezor-suite/actions/workflows/release-connect-bump-versions.yml) |  [.github/workflows/release-connect-bump-versions.yml](https://github.com/trezor/trezor-suite/blob/develop/.github/workflows/release-connect-bump-versions.yml) |
| **[🔌 Connect v9 production release](https://github.com/trezor/trezor-suite/actions/workflows/release-connect-v9-production.yml)** | [![Connect v9 production](https://github.com/trezor/trezor-suite/actions/workflows/release-connect-v9-production.yml/badge.svg)](https://github.com/trezor/trezor-suite/actions/workflows/release-connect-v9-production.yml) |   [.github/workflows/release-connect-v9-production.yml](https://github.com/trezor/trezor-suite/blob/develop/.github/workflows/release-connect-v9-production.yml) |

---

\* signifies a PR check which is not run regularly on develop, so the badge is irrelevant (shows latest PR).