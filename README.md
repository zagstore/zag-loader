<div align="center">

<a href="https://zagloader.zagstore.app/">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/readme/hero-dark.svg">
  <img src="assets/readme/hero-light.svg" width="100%" alt="Zag Loader. Your Device. Your Apps. Native desktop companion for Zag Store.">
</picture>
</a>

<br>

[![Latest release](https://img.shields.io/badge/latest-1.0.0%20(1)-4777f8?style=flat-square)](https://github.com/zagstore/zag-loader/releases/latest)
[![macOS](https://img.shields.io/badge/macOS-13%2B-0f1729?style=flat-square&logo=apple&logoColor=white)](https://zagloader.zagstore.app/)
[![Apple ID signing](https://img.shields.io/badge/signing-Apple%20ID-bc44e5?style=flat-square)](#your-signing-identity)

[**Website**](https://zagloader.zagstore.app/) &nbsp;·&nbsp; [Zag Store](https://github.com/zagstore/zag-store) &nbsp;·&nbsp; [What's new](https://github.com/zagstore/zag-loader/releases/latest) &nbsp;·&nbsp; [Discord](https://discord.zagstore.app/)

<br>

[![Intel download](https://img.shields.io/badge/Download-Intel-4777f8?style=for-the-badge&logo=apple&logoColor=white)](https://zagstore.app/wp-json/zag-analytics/v1/loader/download)
[![Apple Silicon download](https://img.shields.io/badge/Download-Apple%20Silicon-bc44e5?style=for-the-badge&logo=apple&logoColor=white)](https://zagstore.app/wp-json/zag-analytics/v1/loader/download-arm64)

<sub>macOS 13+ &nbsp;·&nbsp; Windows and Linux coming soon</sub>

</div>

<br>

**Your first step into Zag Store.** Zag Loader brings Apple ID signing, device discovery and app installation together in a native desktop companion. Get the latest authenticated Zag Store release onto your iPhone or iPad, or bring your own compatible IPA.

<picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://zagloader.zagstore.app/wp-content/themes/zagstore/assets/images/zloader-window-dark.png">
    <source media="(prefers-color-scheme: light)" srcset="https://zagloader.zagstore.app/wp-content/themes/zagstore/assets/images/zloader-window-light.png">
    <img src="https://zagloader.zagstore.app/wp-content/themes/zagstore/assets/images/zloader-window-light.png" width="900" alt="The native Zag Loader interface, with connected devices and Apple ID signing accounts">
  </picture>

<p align="center"><sub>The Zag Loader interface in Light and Dark appearance.</sub></p>

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/readme/chapter-01-dark.svg">
  <img src="assets/readme/chapter-01-light.svg" width="100%" alt="01. From desktop to device. Connect. Sign. Install. Continue in Zag Store.">
</picture>

<table>
<tr>
<td width="33%" valign="top">

**01 · Connect**

Discover trusted iPhones and iPads over USB or Wi-Fi. Choose your device.

</td>
<td width="33%" valign="top">

**02 · Sign**

Choose your Apple ID and complete any required Apple verification.

</td>
<td width="33%" valign="top">

**03 · Install**

Install the latest Zag Store release or select a compatible IPA.

</td>
</tr>
</table>

With supported Signing Setup handoff, Zag Store can receive your Apple ID signing setup from Loader and continue on your device.

[Installation guide →](https://zagloader.zagstore.app/#getting-started)

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/readme/chapter-02-dark.svg">
  <img src="assets/readme/chapter-02-light.svg" width="100%" alt="02. Signing, made personal. Your Apple IDs, certificates and signing setup.">
</picture>

### Your signing identity

- **Multiple remembered Apple IDs.** Choose which account you want to use for installation.
- **Integrated Anisette.** Apple authentication support without relying on a public Anisette server.
- **Signing Setup handoff.** Transfer supported Apple ID signing setup to Zag Store during installation.
- **App IDs and certificates.** Manage your signing resources and install compatible custom IPAs.

Apple's account verification, signing limits and device requirements still apply. Zag Loader does not remove iOS signature or provisioning checks.

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/readme/chapter-03-dark.svg">
  <img src="assets/readme/chapter-03-light.svg" width="100%" alt="03. Built for the desktop. Native macOS. Two architectures. Signed updates.">
</picture>

**Native SwiftUI.** Light, Dark and System appearance, device discovery and account management in a single window.

**Signed automatic updates.** Check for new desktop releases and install them through the native updater. The initial Intel update path has been verified.

| Platform | Availability |
| :--- | :--- |
| macOS · Intel | [Download DMG](https://zagstore.app/wp-json/zag-analytics/v1/loader/download) |
| macOS · Apple Silicon | [Download DMG](https://zagstore.app/wp-json/zag-analytics/v1/loader/download-arm64) |
| Windows | Coming soon |
| Linux | Coming soon |

> [!NOTE]
> The initial macOS release is ad-hoc signed and not yet notarised by Apple. macOS 13 is the deployment target; physical Apple Silicon and Ventura testing remain outstanding.

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/readme/chapter-04-dark.svg">
  <img src="assets/readme/chapter-04-light.svg" width="100%" alt="04. One ecosystem. Zag Loader and Zag Store, working together.">
</picture>

<table>
<tr>
<td width="50%" valign="top">

### Zag Loader

Your desktop starting point for Apple ID signing, device discovery and app installation.

[Download Zag Loader →](https://zagloader.zagstore.app/)

</td>
<td width="50%" valign="top">

### Zag Store

Discover apps and games, manage sources, sign, install and refresh eligible apps on your iPhone or iPad.

[Explore Zag Store →](https://zagstore.app/)

</td>
</tr>
</table>

## Source and documentation

Zag Loader's application source and shared installer engine live in [zagstore/zag-store](https://github.com/zagstore/zag-store). This repository is its dedicated home for releases, documentation and community feedback.

| | |
| --- | --- |
| [Exact 1.0.0 source revision](https://github.com/zagstore/zag-store/tree/487855f26e471fd978013b48f35a7084d2c20d8d) | Source corresponding to the desktop release |
| [Desktop build instructions](https://github.com/zagstore/zag-store/blob/487855f26e471fd978013b48f35a7084d2c20d8d/tools/zag-loader/README.md) | Development and build documentation |
| [Licensing and third-party credits](THIRD-PARTY.md) | Component notices and licensing |
| [Support](SUPPORT.md) | Help and issue reporting |
| [Security](SECURITY.md) | Private vulnerability reporting |

## Support the ecosystem

Zag Loader and Zag Store are free to use. If you'd like to help support development, visit the [Zag Store website](https://zagstore.app/) or join our [Discord community](https://discord.zagstore.app/).

---

<div align="center">
<img src="assets/zag-loader-icon.png" width="48" alt="">
<br>
<sub><b>Zag Loader</b> · Your Device. Your Apps. · <a href="https://zagloader.zagstore.app/">zagloader.zagstore.app</a></sub>
</div>
