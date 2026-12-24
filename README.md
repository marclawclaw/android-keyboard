> [!WARNING]
> **This is an unofficial fork. It is not affiliated with, endorsed by or supported by FUTO in any manner.**
> It exists only so that we can install our own CI-built, verifiable Android APK of FUTO Keyboard.
> The keyboard is built unmodified from upstream [futo-org/android-keyboard](https://github.com/futo-org/android-keyboard) release tags;
> this fork only adds a CI workflow ([`.github/workflows/obtainium-apk.yml`](.github/workflows/obtainium-apk.yml)) and this section.
> Builds are distributed free of charge for non-commercial purposes under the [FUTO Source First License 1.1](LICENSE.md),
> which is attached to every release. For official builds and to pay for FUTO Keyboard, go to <https://keyboard.futo.tech/>.

## Install via Obtainium (unofficial APK)

[<img src="https://raw.githubusercontent.com/ImranR98/Obtainium/main/assets/graphics/badge_obtainium.png" alt="Get it on Obtainium" height="60">](https://apps.obtainium.imranr.dev/redirect?r=obtainium://add/https://github.com/marclawclaw/android-keyboard)

Tap the badge on your Android phone with [Obtainium](https://github.com/ImranR98/Obtainium) installed, or add
`https://github.com/marclawclaw/android-keyboard` as a GitHub source by hand. Obtainium then tracks this fork's
[releases](https://github.com/marclawclaw/android-keyboard/releases): each one is a universal APK (all ABIs, stable flavor)
built by GitHub Actions from an upstream release tag, signed with this fork's key, with a build-provenance attestation.

**Verify the signing certificate** with [AppVerifier](https://github.com/soupslurpr/AppVerifier): copy the block below,
then open the app in AppVerifier (or share the APK to it) and it compares the installed app against it.

```
org.futo.inputmethod.latin
04:3C:6B:BF:00:3C:27:65:AC:90:B7:84:3E:47:C9:0C:C4:B5:CA:C5:AC:A2:C4:0F:D3:50:B8:AE:75:09:13:65
```

**Verify the build provenance** (proves the APK was produced by this repository's workflow, and from which upstream commit):

```sh
gh attestation verify futo-keyboard-<version>-universal.apk --repo marclawclaw/android-keyboard
```

Things to know:

- The package name is the same as the official stable build (`org.futo.inputmethod.latin`) but the signing key is different,
  so it **cannot update over the official APK or Play Store build**. Uninstall the official one first (your personal
  dictionary and settings go with it unless you export them from the keyboard's settings).
- Crash reporting is disabled in these builds. The payment and licence features are upstream's, unchanged.
- Releases trail upstream: a daily job checks for a new upstream GitHub release and builds its tag.

# FUTO Keyboard

The goal is to make a good modern keyboard that stays offline and doesn't spy on you. This keyboard is a fork of [LatinIME, The Android Open-Source Keyboard](https://android.googlesource.com/platform/packages/inputmethods/LatinIME), with significant changes made to it.

Check out the [FUTO Keyboard website](https://keyboard.futo.tech/) for downloads and more information.

The code is licensed under the [FUTO Source First License 1.1](LICENSE.md).

## Nightly builds

Usually, a build close to the current master is available at [https://dl.keyboard.futo.org/nightly.apk](https://dl.keyboard.futo.org/nightly.apk). Read more about it here: https://docs.keyboard.futo.tech/improvements/nightly

The "Check for updates manually" button in the nightly build will check against the latest nightly, allowing you to get updated this way. It's recommended to check it once immediately after first installation in case an older version got downloaded due to CDN cache.

## Issue tracking and contributing

Please check the GitHub repository to report issues: [https://github.com/futo-org/android-keyboard/](https://github.com/futo-org/android-keyboard/)

The source code is hosted on our [internal GitLab](https://gitlab.futo.org/keyboard/latinime) and mirrored to [GitHub](https://github.com/futo-org/android-keyboard/). As registration is closed on our internal GitLab, we use GitHub instead for issues and pull requests.

If you want to help translate the app, please do so via our Pontoon instance: https://i18n-keyboard.futo.org/

Due to custom license, pull requests to this repository require signing a [CLA](https://cla.futo.org/) which you can do after opening a PR. Contributions to the [layouts repo](https://github.com/futo-org/futo-keyboard-layouts) don't require CLA as they're Apache-2.0

Please do not submit AI-generated pull requests, as these tend to make the codebase more difficult to understand. Pull requests made with clear heavy use of AI may be closed without comment. Please also avoid using AI to write issues, and try to explain it in your own words instead.

## Layouts

If you want to contribute layouts, check out the [layouts repo](https://github.com/futo-org/futo-keyboard-layouts).

## Building

When cloning the repository, you must perform a recursive clone to fetch all dependencies:
```
git clone --recursive https://gitlab.futo.org/keyboard/latinime.git
```

If you forgot to specify recursive clone, use this to fetch submodules:
```
git submodule update --init --recursive
```

You can then open the project in Android Studio and build it that way, or use gradle commands:
```
./gradlew assembleUnstableDebug
./gradlew assembleStableRelease
```

## APK signing

For official FUTO Keyboard versions, you can verify the APK's signing key fingerprint for integrity.

```
Signing key fingerprint for all versions except Google Play:

MD5: 3A:BB:71:C6:BB:E4:92:27:B1:E3:5D:81:01:48:6A:B0
SHA1: 5D:15:B3:6E:C9:6A:96:28:41:09:DD:62:93:0D:9C:39:9F:5F:06:43
SHA-256: 74:3F:AD:58:64:AB:C4:26:50:0B:2D:C2:C4:7C:8A:D3:24:CB:CD:16:03:3F:80:16:99:48:41:35:63:74:F9:95

```

## Maven repository

We have our own maven repository for a few customized dependencies and libraries. The source code for each one is available on our [Forgejo](https://code.futo.org/keyboard/-/packages)