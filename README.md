# SemiJB27 — iOS 27 Semi-Jailbreak Tool

A one-click **iOS 27 semi-jailbreak** tool built on [Terminus](https://github.com/Revealer-team/Terminus) (ANE kernel read/write primitives) and [Cyanide](https://github.com/kolbicz/Cyanide) (userspace tweak injection / Installer / RemoteCall).

> **Definition of a semi-jailbreak**: Temporarily bypasses code signing and sandbox restrictions through kernel read/write to enable userspace tweak injection into SpringBoard / apps; **does not bypass SPTM/PPL, does not write to system partitions, does not install a bootstrap, stops working after a reboot, and must be re-activated**. This is currently the only practical form of jailbreak on iOS 27 for A14 and newer devices.

## Features

- **One-click enable / disable of the semi-jailbreak**: `SemiJB/SemiJBManager` automatically handles the vulnerability window, exact profile matching, Terminus initialization, and KRW verification
- **Live status panel**: displays device model, OS build, matched profile, kernel base/slide, and activation status
- **Apply userspace injection**: triggers enabled tweak / SpringBoard injection actions, reusing Cyanide's Installer, file browser, RemoteCall, and other toolbox features
- **Auto-activate on launch** toggle (only saves the preference; does not persist kernel state)

## Support Scope

| OS Version | Backend | Status |
|---|---|---|
| iOS/iPadOS 27.0 – 27.2.1 | Terminus (ANE) | ✅ Semi-jailbreak, exact device models/builds only |
| iOS/iPadOS 27.3 and later | — | ❌ Apple has patched the ANE parser vulnerability |

Built-in exact profiles can be found in [`Cyanide/terminus/device_profiles`](Cyanide/terminus/device_profiles/):

| Device | Build | Corresponding OS |
|---|---|---|
| `iPhone12,1` (iPhone 11) | `24B156` / `24C65` | iOS 27.2.1 / 27.3 beta* |
| `iPhone12,3` (iPhone 11 Pro) | `24B156` | iOS 27.2.1 |
| `iPhone12,8` (iPhone SE 2) | `24B156` | iOS 27.2.1 |
| `iPhone19,2` (iPhone 18 Pro) | `24A446` | iOS 27.0.1 (verified on a real device) |
| `iPhone19,4` (iPhone Duo) | `24A94425` / `24C65` | iOS 27.1 / 27.3 beta* |

\* Any other unknown device/build combination fails immediately before ANE initialization; a matching kernelcache adaptation needs to be added.

## What the Semi-Jailbreak Can / Cannot Do

| Can do | Cannot do |
|---|---|
| Kernel R/W and temporary AMFI / codesign bypass | Bypass SPTM / PPL (no public solution for A14+) |
| SpringBoard / App userspace tweak injection | Install a bootstrap or persistent rootfs |
| Themes, UI modifications, jailbreak detection bypass, and other tweaks that don't require root | Sileo / Zebra and full tweaks that require real root |
| Reuse Cyanide's Installer / file browser / RemoteCall | Stay activated after a reboot (must be re-run) |

> A12/A13 devices (iPhone XS/XR/11 series/SE2) can be paired with the public Momentarius hardware-level SPTM bypass to achieve a full jailbreak; A14+ devices should use the semi-jailbreak form provided by this tool.

## Building

GitHub Actions is configured with `macos-26-intel` to automatically compile an unsigned IPA (including an iOS 27 `HOST_VM_INFO64` ABI compatibility layer). Local builds require macOS + Xcode:

```sh
SDK=iphoneos ARCHS=arm64e ./build.sh
```

Output: `build/SemiJB27-<version>.ipa` (arm64e, unsigned; you need to sign it yourself for sideloading).

## Known Limitations

- **Offsets must be verified on the actual device**: `offsets_init()` uses the upstream scanning logic; iOS 27 kernel structure offsets may drift on some profiles.
- **Write constraints**: Terminus's publicly documented single-write limit is 1 MiB, a single socket access is ≤8 bytes and restricted to a single 16 KiB kernel page; on the first run it must download the kernelcache for the matching build from Apple's firmware CDN (or use a bundled offline file).
- **Stability**: The semi-jailbreak is a memory-level modification; it is automatically invalidated by an OS update / reboot, which is expected behavior.

## Credits

- Terminus: [Revealer Project](https://github.com/Revealer-team/Terminus) — 0xjohnny, @ecc521, forcequit, htrowii, weezerOSINT
- Cyanide: [kolbicz/Cyanide](https://github.com/kolbicz/Cyanide) / [@zeroxjf](https://github.com/zeroxjf)
- Licenses: AGPL-3.0 (Cyanide) + GPL-3.0 (Terminus, including the Dopamine exception)
