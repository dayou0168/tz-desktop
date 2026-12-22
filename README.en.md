# TZ Desktop 1.0.6 candidate

The [1.0.6 candidate](docs/releases/1.0.6.zh-CN.md) uses the new server public key. Downloads below are for 1.0.5, which cannot establish new authorizations with the replacement server key.

[简体中文](README.md) | **English**

TZ Desktop is a Windows x64 client for Tianze’s private messaging service. It is an independent derivative of [Telegram Desktop](https://github.com/telegramdesktop/tdesktop) and starts in Simplified Chinese by default.

## Downloads

The [1.0.5 LTO release](https://github.com/dayou0168/tz-desktop/releases/tag/1.0.5) includes both Windows builds. Choose the installer or portable ZIP and download the checksum file.

| File | Use |
|---|---|
| [TZ-1.0.5-Setup.exe](https://github.com/dayou0168/tz-desktop/releases/download/1.0.5/TZ-1.0.5-Setup.exe) | **Installer** for a standard Windows installation. |
| [TZ-1.0.5-windows-x64.zip](https://github.com/dayou0168/tz-desktop/releases/download/1.0.5/TZ-1.0.5-windows-x64.zip) | **Portable build**. Extract the entire archive and keep `modules` beside `TZ.exe`. |
| [TZ-1.0.5-symbols.zip](https://github.com/dayou0168/tz-desktop/releases/download/1.0.5/TZ-1.0.5-symbols.zip) | Debug symbols for crash analysis. |
| [SHA256SUMS.txt](https://github.com/dayou0168/tz-desktop/releases/download/1.0.5/SHA256SUMS.txt) | SHA-256 checksums for all three downloads. |

The installer and the portable `TZ.exe` are unsigned. Windows may show an unknown publisher warning. Compare `Get-FileHash .\TZ-1.0.5-Setup.exe -Algorithm SHA256` with the matching entry in `SHA256SUMS.txt` before running the installer. For the portable build, check the ZIP before extraction.

## Signing in

Use a TZ account provisioned by your administrator. Version 1.0.5 adds **Settings → Privacy and Security → Change login password**. Enter your current password and confirm a different new password of at least eight characters. Two-step verification has its own password.

The client connects to `tztg.tianze8.cc:2398` on DC2 with a built-in RSA public key. Share links use `https://tg.tianze8.cc/`. For server configuration, see [TZ Server v1.0.8](https://github.com/dayou0168/tz-server).

## Build and licensing

See the [release checksums](docs/releases/1.0.5.zh-CN.md), [Windows LTO build guide](docs/TZ_WINDOWS_1.0.5_LTO_CODEX.zh-CN.md) and [integration checklist](docs/TZ_PROJECT_HANDOFF.zh-CN.md) in Chinese. The [Windows workflow](.github/workflows/tz-windows-release.yml) is manually triggered and produces build artifacts.

This repository uses [GPLv3 with the OpenSSL exception](LICENSE). See [LEGAL](LEGAL) for additional notices. The following component list and platform guides are upstream references.

## Third-party

* Qt 6 ([LGPL](http://doc.qt.io/qt-6/lgpl.html)) and Qt 5.15 ([LGPL](http://doc.qt.io/qt-5/lgpl.html)) slightly patched
* OpenSSL 3.2.1 ([Apache License 2.0](https://www.openssl.org/source/apache-license-2.0.txt))
* WebRTC ([New BSD License](https://github.com/desktop-app/tg_owt/blob/master/LICENSE))
* zlib ([zlib License](http://www.zlib.net/zlib_license.html))
* LZMA SDK 9.20 ([public domain](http://www.7-zip.org/sdk.html))
* liblzma ([public domain](http://tukaani.org/xz/))
* Google Breakpad ([License](https://chromium.googlesource.com/breakpad/breakpad/+/master/LICENSE))
* Google Crashpad ([Apache License 2.0](https://chromium.googlesource.com/crashpad/crashpad/+/master/LICENSE))
* GYP ([BSD License](https://github.com/bnoordhuis/gyp/blob/master/LICENSE))
* Ninja ([Apache License 2.0](https://github.com/ninja-build/ninja/blob/master/COPYING))
* OpenAL Soft ([LGPL](https://github.com/kcat/openal-soft/blob/master/COPYING))
* Opus codec ([BSD License](http://www.opus-codec.org/license/))
* FFmpeg ([LGPL](https://www.ffmpeg.org/legal.html))
* Guideline Support Library ([MIT License](https://github.com/Microsoft/GSL/blob/master/LICENSE))
* Range-v3 ([Boost License](https://github.com/ericniebler/range-v3/blob/master/LICENSE.txt))
* Open Sans font ([Apache License 2.0](http://www.apache.org/licenses/LICENSE-2.0.html))
* Vazirmatn font ([SIL Open Font License 1.1](https://github.com/rastikerdar/vazirmatn/blob/master/OFL.txt))
* Emoji alpha codes ([MIT License](https://github.com/emojione/emojione/blob/master/extras/alpha-codes/LICENSE.md))
* xxHash ([BSD License](https://github.com/Cyan4973/xxHash/blob/dev/LICENSE))
* QR Code generator ([MIT License](https://github.com/nayuki/QR-Code-generator#license))
* CMake ([New BSD License](https://github.com/Kitware/CMake/blob/master/Copyright.txt))
* Hunspell ([LGPL](https://github.com/hunspell/hunspell/blob/master/COPYING.LESSER))
* Ada ([Apache License 2.0](https://github.com/ada-url/ada/blob/main/LICENSE-APACHE))

## Upstream build references

* [Windows (32-bit and 64-bit)][win]
* [macOS][mac]
* [GNU/Linux using Docker][linux]

[win]: docs/building-win.md
[mac]: docs/building-mac.md
[linux]: docs/building-linux.md

## Thanks to

<a href="https://depot.dev">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://depot.dev/assets/brand/1693758816/depot-logo-horizontal-on-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://depot.dev/assets/brand/1693758816/depot-logo-horizontal-on-light.svg">
    <img alt="Depot" src="https://depot.dev/assets/brand/1693758816/depot-logo-horizontal-on-light.svg" width="150">
  </picture>
</a>

Upstream CI infrastructure sponsored by [Depot](https://depot.dev) — fast GitHub Actions runners.
