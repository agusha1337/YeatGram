# YeatGram

YeatGram is an unofficial desktop client for [Telegram][telegram], forked from [exteraGram Desktop][upstream].

![YeatGram icon](Telegram/Resources/art/icon128.png)

The source code is published under GPLv3 with OpenSSL exception, the license is available [here][license].

## Upstream themes

The original project provides [Light][etg_light_theme] and [Dark][etg_dark_theme] themes. Their source is available in the [upstream themes repository][etg_themes_repo].

## Supported systems

The inherited Windows build targets are

* Windows 7 and above (x64/x32)

## Third-party

* Qt 6 ([LGPL](http://doc.qt.io/qt-6/lgpl.html)) and Qt 5.15 ([LGPL](http://doc.qt.io/qt-5/lgpl.html)) slightly patched
* OpenSSL 1.1.1 and 1.0.1 ([OpenSSL License](https://www.openssl.org/source/license.html))
* WebRTC ([New BSD License](https://github.com/desktop-app/tg_owt/blob/master/LICENSE))
* zlib 1.2.11 ([zlib License](http://www.zlib.net/zlib_license.html))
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
* Vazir font ([SIL Open Font License 1.1](https://github.com/rastikerdar/vazir-font/blob/master/OFL.txt))
* Emoji alpha codes ([MIT License](https://github.com/emojione/emojione/blob/master/extras/alpha-codes/LICENSE.md))
* Catch test framework ([Boost License](https://github.com/philsquared/Catch/blob/master/LICENSE.txt))
* xxHash ([BSD License](https://github.com/Cyan4973/xxHash/blob/dev/LICENSE))
* QR Code generator ([MIT License](https://github.com/nayuki/QR-Code-generator#license))
* CMake ([New BSD License](https://github.com/Kitware/CMake/blob/master/Copyright.txt))
* Hunspell ([LGPL](https://github.com/hunspell/hunspell/blob/master/COPYING.LESSER))

## Build instructions

For a standalone build, use your own Telegram API credentials. Binary auto-updates are disabled by default. Published YeatGram builds appear on the [releases page][releases].

* Windows [(32-bit)][win32] [(64-bit)][win64]
* [GNU/Linux using Docker][linux]

[//]: # (LINKS)
[releases]: https://github.com/agusha1337/YeatGram/releases
[upstream]: https://github.com/xmdnx/exteraGramDesktop
[telegram]: https://telegram.org
[license]: LICENSE
[etg_light_theme]: http://t.me/addtheme/exteraLightTheme
[etg_dark_theme]: http://t.me/addtheme/exteraDarkTheme
[etg_themes_repo]: https://github.com/xmdnx/exteraThemes/
[win32]: docs/building-win.md
[win64]: docs/building-win-x64.md
[linux]: docs/building-linux.md
