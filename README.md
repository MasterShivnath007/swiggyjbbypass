# SwiggyJBBypass — Jailbreak Bypass Tweak for the Swiggy App

A MobileSubstrate tweak that bypasses Swiggy's jailbreak detection and its forced
update banner on iOS 14.x. Originally created as a bounty from
[r/TweakBounty](https://reddit.com/r/TweakBounty) by [Nightwind](https://github.com/NightwindDev)
([original repo](https://github.com/NightwindDev/swiggyjbbypass)), extended by
MasterShivnath007 so it keeps working on iOS 14 after backgrounding/resuming and
suppresses the app update banner.

Bounty thread: https://www.reddit.com/r/TweakBounty/comments/17spyhf/5015_need_a_jailbreak_detection_bypass_for_an_app/

## Tested on

- Swiggy **5.0.7**
- iOS **14.3**
- **Taurine** (rootful / `iphoneos-arm`)

## How it works

1. **Settings rewrite / hooks** — Swiggy writes its jailbreak-detection result to
   `Documents/responses/settings.json` under `ios_enable_jailbreak_detection`.
   The tweak forces that key to `false` (preserving the string/bool type Swiggy
   uses) on launch, foreground, become-active and resign-active, and also hooks
   `NSString`/`NSData` `writeToFile:` and `NSData` `dataWithContentsOfFile:` plus
   `NSJSONSerialization` so any read/write/parse of that file has the key forced off.
2. **IOSSecuritySuite patching** — the app's bundled `IOSSecuritySuite` Swift
   framework exports `IOSSecuritySuite.amIJailbroken()`. The tweak locates the
   symbol with `dlsym` (`$s16IOSSecuritySuiteAAC13amIJailbrokenSbyFZ`) and patches
   its first instructions to `mov w0, #0; ret` (returns `false`).
3. **Objective-C swizzling** — every loaded class/instance method whose selector
   starts with `amIJailbroken` or `isJailbroken` (including AppsFlyerUtils
   wrappers) and returns a scalar is replaced with a stub returning `NO`.
4. **Update-banner suppression** — `ios_app_update_data` versions are forced to
   `0.0.0` (specific-version lists and notes removed) and
   `ios_app_update_framework.isEnabled` is forced to `false`, both in the file and
   in parsed JSON, whether those values are stored as nested dicts or JSON strings.

## Requirements

- Rootful jailbreak with TweakInject / MobileSubstrate support.
- Architecture: `iphoneos-arm` (arm64).
- **Not for rootless jailbreaks** (no `/var/jb` support in this package).

## Install

Download the `.deb` from the Releases page and install with:

```sh
dpkg -i com.nightwind.swiggyjbbypass_0.0.4_iphoneos-arm.deb
```

Or add the APT repository folder (see `swiggyjbbypass-repo/` in this project if
you host it on GitHub Pages) to Sileo/Zebra/Cydia and install `SwiggyJBBypass`.
Respring after installing and launch Swiggy.

## Build from source

Requires [Theos](https://theos.dev) with an iOS 14+ SDK installed.

```sh
export THEOS=/path/to/theos
make package FINALPACKAGE=1 THEOS=$THEOS
```

The `.deb` is emitted into `packages/`. Use `FINALPACKAGE=1` for a clean
`x.y.z` version filename (dev builds otherwise get a `-1` build suffix). A GitHub Actions workflow
(`.github/workflows/build.yml`) builds it in CI with the official Theos container.

## Changelog

See [CHANGELOG.md](CHANGELOG.md).

- **v0.0.1** — initial release by Nightwind: rewrite `ios_enable_jailbreak_detection` in `settings.json` on launch.
- **v0.0.2** — read/write/JSON hooks for `settings.json` (iOS 14 support).
- **v0.0.3** — resume hooks, IOSSecuritySuite Swift patch and ObjC selector swizzling.
- **v0.0.4** — resume hooks (`applicationDidBecomeActive:`, `applicationWillEnterForeground:`, `applicationWillResignActive:`), update-banner suppression (`ios_app_update_data`, `ios_app_update_framework`), clean package version.

## Credits & License

- Original tweak by [Nightwind](https://github.com/NightwindDev/swiggyjbbypass) (MIT).
- iOS 14 fixes and update-banner suppression by MasterShivnath007, 2024–2026.
- Released under the MIT License; see [LICENSE](LICENSE). Modifications are noted there.

## Disclaimer

The hooks are specific to the behavior of Swiggy 5.0.7 and may break on other
versions. Use at your own risk; no warranty is provided. This tweak only alters
local client-side checks and **does not bypass server-side checks**. Respect
Swiggy's terms of service.
