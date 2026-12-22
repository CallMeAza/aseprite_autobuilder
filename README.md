# Aseprite Auto Build

[![Auto build Aseprite](https://github.com/hardingadonis/aseprite-auto-build/actions/workflows/auto-build.yml/badge.svg)](https://github.com/hardingadonis/aseprite-auto-build/actions/workflows/auto-build.yml)
![GitHub contributors](https://img.shields.io/github/contributors/hardingadonis/aseprite-auto-build)
![GitHub top language](https://img.shields.io/github/languages/top/hardingadonis/aseprite-auto-build)
![GitHub repo size](https://img.shields.io/github/repo-size/hardingadonis/aseprite-auto-build)
![GitHub License](https://img.shields.io/github/license/hardingadonis/aseprite-auto-build)

> Auto build Aseprite via GitHub Actions

## About:

[Aseprite](https://www.aseprite.org/) is a popular animated sprite editor and pixel art tool. While Aseprite is a paid application, its [source code is publicly available](https://github.com/aseprite/aseprite) and can be compiled for free for personal use under its [EULA](https://github.com/aseprite/aseprite/blob/main/EULA.txt).

This project uses **GitHub Actions** to automatically:

1. Fetch the latest stable release of Aseprite from the official repository
2. Download the required [Skia](https://github.com/aseprite/skia) library
3. Compile Aseprite for **Windows x64**
4. Bundle the required **OpenSSL 3** DLLs with the binary
5. Upload the result to a **draft** GitHub Release

This means you can simply use this repository as a template and get a ready-to-use Aseprite build without needing to set up a local build environment.

> [!IMPORTANT]
> Only supports Windows x64

> [!NOTE]
> You don't need to install OpenSSL. The required DLLs are included in the ZIP file.

## Usage:

- Click `Use this template` to create a new repository.
- Wait for the build to complete.
- Download the ZIP file from the draft release in the `Releases` section.
- Extract **all** the files into the same folder.
- Run `aseprite.exe`.

## Troubleshooting:

If you see `libcrypto-3-x64.dll was not found`, make sure you extracted the whole ZIP and that the DLL is in the same folder as `aseprite.exe`.

## YouTube:

[![YouTube](https://img.youtube.com/vi/Qx4GaWHLt40/0.jpg)](https://www.youtube.com/watch?v=Qx4GaWHLt40)

## Contributors:

<a href="https://github.com/hardingadonis/aseprite-auto-build/graphs/contributors">
    <img src="https://contrib.rocks/image?repo=hardingadonis/aseprite-auto-build" />
</a>

## Licenses:

- [Auto Build Aseprite](https://github.com/hardingadonis/aseprite-auto-build) is under the [MIT license](https://github.com/hardingadonis/aseprite-auto-build/blob/main/LICENSE).
- [OpenSSL 3](https://www.openssl.org/) is distributed under the [Apache License 2.0](https://www.openssl.org/source/license.html).
