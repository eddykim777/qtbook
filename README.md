# Qt Korea Developer Community: Qt Books and Examples

A free book on Qt 6 in ten languages, with 201 example projects. It covers C++, Qt Quick, Python, Android, webOS, WebAssembly, Embedded Linux, and HarmonyOS.

Community website: [www.qt-dev.com](https://www.qt-dev.com)

## Latest version: 3.0 (January 5, 2027)

**Qt 6 Programming**, for Qt 6.12 LTS. All editions have the same content and use the same examples.

**Examples for all editions: [Download ZIP](https://github.com/eddykim777/qtbook/raw/master/v3.0_January%205%2C%202027/v3.0_Qt_6_Programming_Examples_2027.01.05.zip) (15 MB)**

| Language | Book |
|---|---|
| English | [Download PDF](https://github.com/eddykim777/qtbook/raw/master/v3.0_January%205%2C%202027/v3.0_Qt_6_Programming_%5BEnglish%5D_2027.01.05.pdf) (50 MB) |
| Korean (original) · 한국어 | [Download PDF](https://github.com/eddykim777/qtbook/raw/master/v3.0_January%205%2C%202027/v3.0_Qt_6_Programming_%5BKorean%5D_2027.01.05.pdf) (54 MB) |
| Arabic · العربية | [Download PDF](https://github.com/eddykim777/qtbook/raw/master/v3.0_January%205%2C%202027/v3.0_Qt_6_Programming_%5BArabic%5D_2027.01.05.pdf) (52 MB) |
| Chinese (Simplified) · 简体中文 | [Download PDF](https://github.com/eddykim777/qtbook/raw/master/v3.0_January%205%2C%202027/v3.0_Qt_6_Programming_%5BChinese%5D_2027.01.05.pdf) (55 MB) |
| French · Français | [Download PDF](https://github.com/eddykim777/qtbook/raw/master/v3.0_January%205%2C%202027/v3.0_Qt_6_Programming_%5BFrench%5D_2027.01.05.pdf) (51 MB) |
| Hebrew · עברית | [Download PDF](https://github.com/eddykim777/qtbook/raw/master/v3.0_January%205%2C%202027/v3.0_Qt_6_Programming_%5BHebrew%5D_2027.01.05.pdf) (51 MB) |
| Hindi · हिन्दी | [Download PDF](https://github.com/eddykim777/qtbook/raw/master/v3.0_January%205%2C%202027/v3.0_Qt_6_Programming_%5BHindi%5D_2027.01.05.pdf) (63 MB) |
| Japanese · 日本語 | [Download PDF](https://github.com/eddykim777/qtbook/raw/master/v3.0_January%205%2C%202027/v3.0_Qt_6_Programming_%5BJapanese%5D_2027.01.05.pdf) (55 MB) |
| Russian · Русский | [Download PDF](https://github.com/eddykim777/qtbook/raw/master/v3.0_January%205%2C%202027/v3.0_Qt_6_Programming_%5BRussian%5D_2027.01.05.pdf) (53 MB) |
| Spanish · Español | [Download PDF](https://github.com/eddykim777/qtbook/raw/master/v3.0_January%205%2C%202027/v3.0_Qt_6_Programming_%5BSpanish%5D_2027.01.05.pdf) (51 MB) |

The Korean edition is the original. The other editions are translations of it.

Version 3.0 combines the three books of version 2.0 (Qt 6 Programming, QML, and Qt for WebAssembly) into one and was rewritten from the beginning for Qt 6.12.

## What is in the book

| Part | Topic | What you build |
|---|---|---|
| 1 | Qt 6 C++ | Desktop applications |
| 2 | Qt Quick | User interfaces with touch and animation |
| 3 | PySide6 | Applications written in Python |
| 4 | Android | Smartphone apps |
| 5 | webOS | Apps for webOS OSE and LG TVs |
| 6 | WebAssembly | Apps that run in a web browser |
| 7 | Embedded Linux | Devices with a screen |
| 8 | HarmonyOS | HarmonyOS apps |

If you are new to Qt, start with Part 1. If you use Python, you can start with Part 3.

## Using the examples

1. Extract the ZIP file to a short path without spaces, such as `C:\QtBook`.
2. For a C++ or QML example, open `CMakeLists.txt` in the folder of the example with Qt Creator.
3. For Python, Android, webOS, WebAssembly, Embedded Linux, and HarmonyOS, follow the steps in the `README.md` file inside the ZIP file.

The examples were tested with Qt 6.12.1 and PySide6 6.12.1. The examples of Parts 4 to 8 were tested on emulators and virtual machines, not on real devices.

## Earlier versions

- [Version 2.0](v2.0_July%2021%2C%202024) (2024): Qt 6 Programming, QML, and Qt for WebAssembly as separate books, in Korean and English
- Versions 0.9 (2014) to 1.6 (2022) are in the other version folders of this repository.

## Contributing

Found an error in the book or an example? Please [open an issue](https://github.com/eddykim777/qtbook/issues) with the version, the language, and the page or example path. Pull requests are welcome.

## License

- **Example code:** the original example code is released under the [MIT License](LICENSE).
- **Third-party components:** some examples include code, fonts, pictures, or libraries under other licenses. See [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
- **Qt modules:** Qt is not part of the version 3.0 examples and has its own licenses. Some examples use modules that the Community edition offers only under the GPLv3, such as Qt Graphs, Qt Canvas Painter, Qt HTTP Server, Qt GRPC, Qt Virtual Keyboard, and Qt Wayland Compositor. Qt for WebAssembly is also under the GPLv3. If you distribute a program built with them, the GPLv3 applies to that program. Appendix B of the book lists the license of each module.
- **Books (PDF):** Copyright (c) Dae jin Kim. The books are free to download and read, and are not covered by the MIT License.

Qt is a trademark of The Qt Company Ltd. This is an independent community project.
