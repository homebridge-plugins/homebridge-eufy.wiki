# Installation and Configuration

## 1. Pre-requirements
- **Homebridge**: Ensure you have Homebridge installed (version >= 1.9.0).
- **Homebridge UI**: It's highly recommended to have the Homebridge UI installed.
- **Node Versions**: The plugin supports Node.js v20, v22, and v24. See the [Node.js Compatibility](https://github.com/homebridge-plugins/homebridge-eufy-security/wiki/Node.js-Compatibility-with-Eufy-Security-Plugin) page for streaming-compatible versions.
- **Dedicated Admin Account**: Before proceeding, [create a dedicated admin account](https://github.com/homebridge-plugins/homebridge-eufy-security/wiki/Create-a-dedicated-admin-account-for-Homebridge-Eufy-Security-Plugin) for the plugin.

## **Installation**

### Via Homebridge UI
1. Navigate to the 'Plugins' page.
2. Search for `homebridge-eufy-security`.
3. Click 'Install'.

### Manual Installation
For platforms that support global plugin installations:
```bash
sudo npm i @homebridge-plugins/homebridge-eufy-security -g
```

## 3. Configure

If you use the Homebridge UI then a configuration screen will appear after installing the plugin where you can enter your Eufy credentials.

See below for more information on configuration options, JSON configuration templates and other optional settings if you like to edit the configuration manually.

## 4. Restart

And voila your supported Eufy Security devices _should_ be added to your Homebridge instance.

# Configuration

## 1. First setup / Login

After installation of the plugin a configuration pop up will automatically appear. If it does not, simply go to the 'Plugins' page and click 'Settings' on the plugin tile.

You will be greeted with a login page. Please enter your eufy credentials for the [dedicated admin account](https://github.com/homebridge-plugins/homebridge-eufy-security/wiki/Create-a-dedicated-admin-account-for-Homebridge-Eufy-Security-Plugin). It is important to choose the same country that you have set up in your eufy account!

<img width="454" alt="image" src="https://github.com/homebridge-plugins/homebridge-eufy-security/assets/3996456/966ba8b3-eee2-4842-9553-d93ae47abca7">

If you have enabled 2FA the config ui will guide you through the process. After successfully logging in, you should see an overview of the eufy devices that are connected to your account.

<img width="720" alt="image" src="https://github.com/homebridge-plugins/homebridge-eufy-security/assets/3996456/21c41d44-1eff-4484-bc32-0517b9215041">

## 2. Initial Configuration

From the overview you have access to the 'Plugin Settings' and individual settings for every device. For the latter you simply click the icon of the appropriate device.<br>
The available settings for every device depend on the type of device. **Please take note that some devices act both as camera and station at the same time. That is why these devices show up multiple times in the overview.**

### 2.1 Plugin Settings

<img width="766" alt="image" src="https://github.com/homebridge-plugins/homebridge-eufy-security/assets/3996456/2ce1dc49-90a9-45c0-a025-3f5abb68f55c">

Here you can change some settings regarding the overall behaviour of the plugin.<br>
Also you can download log files if you have trouble with the plugin, or you can remove all associated files from the homebridge storage path. See [Reset/Clear](https://github.com/homebridge-plugins/homebridge-eufy-security/wiki/Basic-Troubleshooting#reset--clear) for more information.

### 2.2 Device Settings

After clicking on a device you can edit it's settings. The available settings depend on the type of device.

All devices can be ignored, so that they will not be added to HomeKit by the plugin. This is useful if one of your devices has native HomeKit capabilities and you don't want it to be added twice in HomeKit.

Most settings are self-explanatory, but here are some tipps to get you started:

- New cameras will first handled as motion sensors only. To enable camera mode, set the appropriate option in it's settings. (This does not apply to doorbells, since these will always be handled as cameras).

- Audio is **not** enabled by default.

- Please consider unbridging devices if it is available, since this can improve stability. See [Unbridged and Bridged Mode](https://github.com/homebridge-plugins/homebridge-eufy-security/wiki/Bridged-and-Unbridged-Mode-and-Problems) for more information.

- Depending on your hardware please be cautious. It might well be that a Raspberry Pi is not capable of streaming, delivering up-to-date snapshots and process the data needed for HomeKit Secure Video at the same time.

A detailed overview over the advanced settings regarding streaming can be found [here](https://github.com/homebridge-plugins/homebridge-eufy-security/wiki/Streaming-Settings#advanced-video-config-settings-explained)

A guide to HomeKit Secure Video can be found [here](https://github.com/homebridge-plugins/homebridge-eufy-security/wiki/HomeKit-Secure-Video)

## 3. Check the offical eufy App

Although the plugin incorporates a lot of own functionality, many of it is dependent on the data provided by the eufy devices. Some settings can only be made in the official eufy app. A few examples are:

- Settings for input stream quality (that's then encoded for HomeKit). See [here](https://github.com/homebridge-plugins/homebridge-eufy-security/wiki/Streaming-Settings#basic-troubleshooting).
- Settings for push notifications. These are necessary to update the devices status reliably. See [here](https://github.com/homebridge-plugins/homebridge-eufy-security/wiki/Common-Issues#devices-get-no-updates-motion-events-sensors-do-not-show-their-correct-status).
- Settings for motion detection.
- ...

## 4. Supported Devices

This plugin depends on the [eufy-security-client](https://github.com/bropat/eufy-security-client) library to establish the connection to the eufy devices. We try to convert the devices capabilities to HomeKit as close as possible to the native ones found in the eufy app, but sometimes the functions are not (yet) available through the underlying library.

You can find a list of supported devices for this library here: [Supported Devices through eufy-security-client](https://bropat.github.io/eufy-security-client/#/supported_devices).

## 5. Manual Configuration

_**If 2FA is activated on your account, or there is a captcha request while logging in, you will have to use the configuration screen via the 'Plugins' page of Homebridge UI. Otherwise the plugin will not be able to log you in!**_

### Required Settings
Add the following to your configuration file in the appropriate place. The following are the basic required fields.
```json
{
  "platform": "EufySecurity",
  "username": "************",
  "password": "************"
}
```
* ⚠️ The `"platform": "EufySecurity"` line **must not** be changed
* both `username` and `password` are required 

We advise you to [use Family/Guest Account](https://support.eufylife.com/s/article/Share-Your-eufySecurity-Devices-With-Your-Family) dedicated for the plugin instead of your current credential you're using for Eufy Security App. **You must set admin right and not guest rights.**

We recommend to [enable 2FA](https://support.eufylife.com/s/article/Two-Step-Verification-for-eufySecurity-App).
<br><br>

### Optional Settings
| Entry                  | Type   | Default | Explanation                                                                                                                     |
|------------------------|--------|---------|---------------------------------------------------------------------------------------------------------------------------------|
| `pollingIntervalMinutes` | number | `10`       | This setting sets the period in minutes at which the client will refresh the devices data from the eufy cloud. _Normal updates will be gotten through push notifications._                                                                                                   |
| `CameraMaxLivestreamDuration` | number | `30`       | How long before a livestream is automatically ended. (in seconds)                                                                                                   |
| `enableDetailedLogging`  | boolean | `false`       | This enables debug messages in the log output. See [Logging](https://github.com/homebridge-plugins/homebridge-eufy-security/wiki/Basic-Troubleshooting#enable-logging) for more detail. |
| `ignoreStations`         | array  | `[]`      | Serial numbers of stations to ignore listed here (separated by a comma)                                                             |
| `ignoreDevices`          | array  | `[]`      | Serial numbers of devices to ignore listed here (separated by a comma)                                                                                                |
| `hkHome`                 | number | `1`       | Change how Home mode in the HomeKit security system is mapped to the modes in the Eufy App                                      |
| `hkAway`                 | number | `0`       | Change how Away mode in the HomeKit security system is mapped to the modes in the Eufy App                                      |
| `hkNight`                | number | `3`       | Change how Night mode in the HomeKit security system is mapped to the modes in the Eufy App                                     |
| `hkOff`                  | number | `63`      | Change how Off mode in the HomeKit security system is mapped to the modes in the Eufy App                                       |
| `country`          | string  | `US`      | Eufy Country selected during the install process (need to be changed if you have set another country in your eufy account)                                                                                                   |

Here is Config JSON example

```json
{
    "platform": "EufySecurity",
    "username": "xxxxxxxxxxxxxxx",
    "password": "xxxxxxxxxxxxxxx",
    "pollingIntervalMinutes": 30,
    "hkHome": 1,
    "hkAway": 0,
    "hkNight": 3,
    "hkOff": 63,
    "enableDetailedLogging": 0,
    "ignoreStations": [],
    "ignoreDevices": [],
    "country": "US",
    "CameraMaxLivestreamDuration": 30
}
```