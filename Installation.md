## 1. Pre-requirements
[Create a dedicated admin account for Homebridge Eufy Security Plugin](https://github.com/samemory/homebridge-eufy-security/wiki/Create-a-dedicated-admin-account-for-Homebridge-Eufy-Security-Plugin)

## 2. Install
### Homebridge UI

Simply go to the 'Plugins' page, search homebridge-eufy-security and click 'Install'.
### Manually

This will only work if you are using a platform which installs plugins globally.

    sudo npm i homebridge-eufy-security -g

## 3. Configure

If you use the Homebridge UI then a configuration screen will appear after installing the plugin where you can enter your Eufy credentials.

See the Configuration page for JSON configuration templates and other optional settings if editing the configuration manually.
## 4. Restart

And voila your supported Eufy Security devices _should_ be added to your Homebridge instance.