# Beta Versions

Beta versions contain new features and fixes being tested before stable release. There is no need to uninstall your current version — installing a beta replaces it.

**Current versions:**

[![latest](https://img.shields.io/npm/v/@homebridge-plugins%2Fhomebridge-eufy-security?color=green&label=latest)](https://www.npmjs.com/package/@homebridge-plugins/homebridge-eufy-security)
[![beta](https://img.shields.io/npm/v/@homebridge-plugins%2Fhomebridge-eufy-security/beta?label=beta)](https://www.npmjs.com/package/@homebridge-plugins/homebridge-eufy-security)

---

## Install via Homebridge UI

1. Go to the Plugins page
2. Click 🔧 on the `homebridge-eufy-security` widget
3. Use **Install Previous Version** to select a beta version

<img width="709" alt="Settings menu" src="https://github.com/homebridge-plugins/homebridge-eufy-security/assets/3996456/7303344f-891c-4b5f-9fb3-57c17ec4b4c9">

The latest beta is usually at the top of the version list.

<img width="655" alt="Version selector" src="https://github.com/homebridge-plugins/homebridge-eufy-security/assets/3996456/4f8e9242-b0b5-4c94-b048-9157136e4581">

## Install via Docker

```bash
# Install beta
docker exec <container-name> npm install @homebridge-plugins/homebridge-eufy-security@beta

# Revert to stable
docker exec <container-name> npm install @homebridge-plugins/homebridge-eufy-security@latest
```

## Install via CLI

These commands work on platforms that install plugins globally.

```bash
# Install beta
sudo npm install @homebridge-plugins/homebridge-eufy-security@beta -g

# Install a specific version
sudo npm install @homebridge-plugins/homebridge-eufy-security@4.6.0-beta.1 -g

# Revert to stable
sudo npm install @homebridge-plugins/homebridge-eufy-security@latest -g
```

**Restart Homebridge after changing versions.**

## Feedback

If you experience issues with a beta version, [create an issue on GitHub](https://github.com/homebridge-plugins/homebridge-eufy-security/issues/new/choose) and mention which beta version you're using.

---

## Current Beta Features

### Experimental Mode

Experimental Mode can be enabled via Plugin Settings. This changes device behaviour in ways that are not officially supported by Eufy.

<img src="./img/experimental-mode.png" width="650">

**Use at your own risk.** We are not responsible for unwanted behaviour or damages.

Current experimental features:
- Enable RTSP streaming on devices that don't natively support it

---

## Building from Source

For contributors who want to test with the development branch of `eufy-security-client`:

### Prepare

Create `/etc/profile.d/nvm.sh`:
```bash
#!/bin/bash
export PATH="/opt/homebridge/bin:$PATH"
```

Clone and build the plugin:
```bash
git clone https://github.com/homebridge-plugins/homebridge-eufy-security.git
cd homebridge-eufy-security
npm install
npm run build
npm link
```

### Build with dev library

Add the submodule and fetch the develop branch:
```bash
git submodule add -b develop https://github.com/bropat/eufy-security-client.git eufy-security-client
```

Compile:
```bash
cd eufy-security-client/
npm install
npm run build
npm link
cd ..
npm add eufy-security-client/
npm install
npm run build
```
