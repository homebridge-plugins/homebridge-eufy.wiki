<p align="center">
   <a href="https://github.com/homebridge-plugins/homebridge-eufy-security"><img src="https://raw.githubusercontent.com/wiki/homebridge-plugins/homebridge-eufy-security/img/homebridge-eufy-security.png" width="456px"></a>
</p>

<p align="center">
   <a href="https://www.npmjs.com/package/@homebridge-plugins/homebridge-eufy-security"><img src="https://img.shields.io/npm/v/@homebridge-plugins%2Fhomebridge-eufy-security?color=green&label=latest" alt="latest"></a>
   <a href="https://www.npmjs.com/package/@homebridge-plugins/homebridge-eufy-security"><img src="https://img.shields.io/npm/v/@homebridge-plugins%2Fhomebridge-eufy-security/beta?label=beta" alt="beta"></a>
   <a href="https://github.com/homebridge/homebridge/wiki/Verified-Plugins"><img src="https://badgen.net/badge/homebridge/verified/purple" alt="verified-by-homebridge"></a>
   <a href="https://www.npmjs.com/package/@homebridge-plugins/homebridge-eufy-security"><img src="https://img.shields.io/npm/dt/@homebridge-plugins%2Fhomebridge-eufy-security" alt="downloads"></a>
   <a href="https://discord.com/channels/432663330281226270/876907345962229791"><img src="https://img.shields.io/discord/432663330281226270?color=728ED5&logo=discord&label=discord" alt="discord"></a>
</p>

---

A Homebridge plugin that exposes Eufy Security devices to Apple HomeKit. It supports live streaming, HomeKit Secure Video recording, doorbells, locks, sensors, and station guard modes.

- Requires a dedicated Eufy Security admin account — see [Installation](https://github.com/homebridge-plugins/homebridge-eufy-security/wiki/Installation-and-Configuration)
- Supports OTP validation by email and CAPTCHA

---

## Prerequisites

| Requirement | Details |
|---|---|
| [Homebridge](https://homebridge.io) | `>=1.9.0` |
| Node.js | `20`, `22`, or `24` — see [Node.js Compatibility](https://github.com/homebridge-plugins/homebridge-eufy-security/wiki/Node.js-Compatibility-with-Eufy-Security-Plugin) for streaming details |
| Homebridge UI | Recommended for configuration. Mandatory if 2FA is enabled. |

---

## Quick Links

| Setup | Features | Help |
|---|---|---|
| [Installation & Configuration](https://github.com/homebridge-plugins/homebridge-eufy-security/wiki/Installation-and-Configuration) | [Streaming](https://github.com/homebridge-plugins/homebridge-eufy-security/wiki/Streaming-Settings) | [Troubleshooting](https://github.com/homebridge-plugins/homebridge-eufy-security/wiki/Basic-Troubleshooting) |
| [Bridged & Unbridged Mode](https://github.com/homebridge-plugins/homebridge-eufy-security/wiki/Bridged-and-Unbridged-Mode-and-Problems) | [HomeKit Secure Video](https://github.com/homebridge-plugins/homebridge-eufy-security/wiki/HomeKit-Secure-Video) | [Common Issues](https://github.com/homebridge-plugins/homebridge-eufy-security/wiki/Common-Issues) |
| [Uninstallation](https://github.com/homebridge-plugins/homebridge-eufy-security/wiki/Uninstallation) | | [Node.js Compatibility](https://github.com/homebridge-plugins/homebridge-eufy-security/wiki/Node.js-Compatibility-with-Eufy-Security-Plugin) |
| | | [Beta Versions](https://github.com/homebridge-plugins/homebridge-eufy-security/wiki/Beta-Versions) |
| | | [Support Request](https://github.com/homebridge-plugins/homebridge-eufy-security/issues/new/choose) |
| | | [Changelog](https://github.com/homebridge-plugins/homebridge-eufy-security/blob/master/CHANGELOG.md) |

## Supported Devices

This plugin depends on the [eufy-security-client](https://github.com/bropat/eufy-security-client) library. You can find a list of supported devices here: [Supported Devices](https://bropat.github.io/eufy-security-client/#/supported_devices).

---

## Supporting

If you appreciate this plugin and want to support the work we do:

**Active Contributors**

- **[lenoxys](https://github.com/sponsors/lenoxys)**
- **[schliemann](https://github.com/schliemann)**
- **[thieren](https://ko-fi.com/thieren)**

**The guy who started it all**

- **[samemory](https://ko-fi.com/S6S24XCVJ)**

**And also**

Big thanks to **[bropat](https://github.com/bropat)** who made this possible. You can support him [here](https://ko-fi.com/bropat).

---

*This project is not affiliated with Anker or Eufy Security. Use entirely at your own risk — see licence for details.*
