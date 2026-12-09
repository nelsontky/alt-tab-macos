# Building this fork

This fork of [AltTab](https://github.com/lwouis/alt-tab-macos) unlocks every Pro feature. The `unlocked` branch carries a small patch on top of upstream `master`:

| File | Change |
|------|--------|
| `src/pro/license/LicenseManager.swift` | The app's license state is always Pro. It never starts the trial, never reads the license from the Keychain, and never contacts the license server. Pro settings that an expired official install had downgraded are restored on launch. |
| `src/vendors/SparkleDelegate.swift` | Self-updates are turned off. Official releases are signed with the same update key, so Sparkle would otherwise replace this build with the official, gated app. To update, pull and rebuild (see [Updating](#updating)). |

Unit tests build their own license objects, so they still test the real license logic.

## Requirements

- macOS 12 or later.
- **Xcode**, the full app from the App Store or [developer.apple.com](https://developer.apple.com/download/applications/). The Command Line Tools alone can't build a macOS app. Upstream CI builds with Xcode 27.1.

Point the command-line tools at Xcode and accept its license once:

```sh
sudo xcode-select -s /Applications/Xcode.app/Contents/Developer
sudo xcodebuild -license accept
xcodebuild -runFirstLaunch
```

## One-time setup

### 1. Get the code

```sh
git clone -b unlocked git@github.com:nelsontky/alt-tab-macos.git
cd alt-tab-macos
git remote add upstream https://github.com/lwouis/alt-tab-macos.git
```

If you already have a checkout, make sure you're on the `unlocked` branch and have an `upstream` remote (`git remote -v`).

### 2. Create a local code-signing certificate

```sh
scripts/codesign/setup_local.sh
rm -f codesign.conf codesign.key codesign.crt codesign.p12
```

This creates a self-signed certificate named `Local Self-Signed` in your login keychain. macOS asks for your password to trust it. The second line deletes the temporary key files the script leaves in the repo. The certificate stays in your keychain.

You need this because macOS ties the Accessibility and Screen Recording permissions to the app's signature. Signing every build with the same certificate keeps those permissions across rebuilds. If you delete or recreate the certificate, you'll have to grant them again.

Check that it worked:

```sh
security find-identity -v -p codesigning   # should list "Local Self-Signed"
```

## Build

Run this from the repo root for every build, including after each update:

```sh
cat > config/local.xcconfig <<EOF
CODE_SIGN_IDENTITY = Local Self-Signed
OTHER_CODE_SIGN_FLAGS = --timestamp=none --deep --options runtime
CURRENT_PROJECT_VERSION = $(sed -nE 's/^#+ \[([0-9]+\.[0-9]+\.[0-9]+)\].*/\1/p' changelog.md | head -1)
EOF

xcodebuild -project alt-tab-macos.xcodeproj -scheme Release -configuration Release \
  -derivedDataPath DerivedData -quiet
```

`config/local.xcconfig` is gitignored, and the Release config reads it last, so its settings win:

- `CODE_SIGN_IDENTITY` replaces upstream's Developer ID, which only the maintainer has.
- `OTHER_CODE_SIGN_FLAGS` skips Apple's timestamp server, which only matters for notarized releases.
- `CURRENT_PROJECT_VERSION` sets the app version to the latest version in `changelog.md`. Don't skip it: without it the app reports version `1`. AltTab uses its version to decide which one-time settings migrations to run, so a wrong version can skip migrations or run them again later.

The first build takes a few minutes. The app ends up at `DerivedData/Build/Products/Release/AltTab.app`.

Use the `Release` scheme. `Debug` builds also open QA and debugging windows meant for AltTab's developers.

## Install

```sh
pgrep -x AltTab >/dev/null && osascript -e 'quit app "AltTab"' && sleep 1
rm -rf /Applications/AltTab.app
ditto DerivedData/Build/Products/Release/AltTab.app /Applications/AltTab.app
open /Applications/AltTab.app
```

**The first time only, if you used the official AltTab before:** the official app and your build have different signatures. macOS then lists AltTab as already allowed, but the permission doesn't actually work for your build. Clear the old entries before launching, then grant the permissions again when AltTab asks:

```sh
tccutil reset Accessibility com.lwouis.alt-tab-macos
tccutil reset ScreenCapture com.lwouis.alt-tab-macos
```

Your AltTab settings carry over, because they're stored by bundle ID.

### Check that it worked

- The button at the bottom of the Settings sidebar says **Pro activated**.
- No trial countdown, welcome letter, or "Get Pro" prompts appear.
- You can turn on each Pro feature without Settings sending you to the Upgrade tab: the App Icons & Titles styles, Search, Auto Size, and up to 9 shortcuts.

## Updating

```sh
git checkout unlocked
git fetch upstream
git merge upstream/master
git push origin unlocked
```

Then run the [Build](#build) and [Install](#install) steps again. Once you've done the one-time permission reset, you don't need it again as long as you keep the same certificate.

If the merge conflicts, it's almost certainly in one of the two files in the table above. Keep upstream's changes and put the fork's lines back in. To list them:

```sh
git grep -n "unlocksAllFeatures\|mayPerform" -- src
```

If upstream redesigns its licensing and the patch no longer fits, the idea stays the same. Make `LicenseManager.shared` report `.pro` without touching the Keychain, and refuse Sparkle update checks.

## Things to know

- **Check for updates** in the menu bar and in Settings shows an "Updates are turned off" error. That's on purpose.
- The Upgrade tab still shows **My account** and **Deactivate**. They're tied to upstream's license server and do nothing useful here, so ignore them.
- The in-app feedback form sends reports to the upstream maintainer. Before reporting a bug there, check that it also happens in the official build.
- GitHub Actions is turned off on this fork. The workflow is upstream's release pipeline and needs their secrets.
- AltTab is GPL-3.0. If you give a build to someone, you must also give them access to its source. This public fork covers that.
