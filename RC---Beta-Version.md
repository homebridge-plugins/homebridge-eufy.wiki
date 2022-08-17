If you're feeling brave, we also have a beta or release candidate version, often with new features or code changes that need testing. There are different methods of updating, based on the platform that you are running Homebridge on.

There is no need to uninstall your current version of the plugin for any of these platforms.

The current beta version of the plugin is: 

[![npm](https://img.shields.io/npm/v/homebridge-eufy-security/beta?label=beta)](https://github.com/homebridge-eufy-security/plugin/wiki/RC---Beta-Version)

The current release candidate version of the plugin is: 

[![npm](https://img.shields.io/npm/v/homebridge-eufy-security/beta?label=rc)](https://github.com/homebridge-eufy-security/plugin/wiki/RC---Beta-Version)


### Homebridge (UI)
Go to Plugin menu, then on the `homebridge-eufy-security` widget, click on 🔧.

You can use the 'Install Previous Version' feature to install a beta version.

![Advanced Settings](./img/advanced-settings.png)

This icon can be used to select a version of the plugin to install. The latest beta version is usually at the top of the list.


![Version Settings](./img/versiontoinstall.png)


### Homebridge (Docker)

If Homebridge is installed using Docker use the following commands.

To install the beta version:

    docker exec <container-name> npm install homebridge-eufy-security@beta

To install the release candidate version:

    docker exec <container-name> npm install homebridge-eufy-security@rc

To revert back to the latest stable version:

    docker exec <container-name> npm install homebridge-eufy-security@latest

### Homebridge (CLI)

These commands will only work if you are using a platform which installs plugins globally.

To install the beta, run the following command in your Homebridge terminal.

    sudo npm install homebridge-eufy-security@beta -g

or if you wish specific version of a beta

    sudo npm install homebridge-eufy-security@1.1.1-beta.39 -g

To install the release candidate, run the following command in your Homebridge terminal.

    sudo npm install homebridge-eufy-security@rc -g

To revert back to the stable version, run the following command in your Homebridge terminal.

    sudo npm install homebridge-eufy-security@latest -g

You will need to restart Homebridge each time you change the version of the plugin.

## Feedback

If you experience an issue with the beta package then do create an issue on GitHub and mention that you are using the beta 😄.

## Build Bropat dev lib

Add submodule and Fetch Dev branch
```
git submodule add -b develop https://github.com/bropat/eufy-security-client.git eufy-security-client
```
Compil
```
cd eufy-security-client/
npm install
npm run build
npm link
cd ..
npm add eufy-security-client/
npm install
npm run build
```

