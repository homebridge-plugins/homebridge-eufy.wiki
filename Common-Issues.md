You will find some solution provided by the community.

Please have a try before opening an issue to us.

***

### Latest version

Make sure to update to the latest version of the homebridge and the plugin

### Reinstall ?

Uninstall the plugin and reinstall : 

```sudo npm uninstall homebridge-eufy-security -g```

then :

```sudo npm install homebridge-eufy-security -g```

Also check the following notes about issues when updating the plugin.

### Update issues

Sometimes it can happen that you encounter problems after updating to a new version especially if you're testing new beta versions.
This can have many causes, but usually has something to do with caching in some form:

- Config-UI cache issues

The new config ui (introduced in 2.0.0) can be the cause of some issues if you didn't empty your browser cache. (see https://github.com/homebridge/plugin-ui-utils/blob/master/DEVELOPMENT.md for reference)

If you experience issues after updating please try to empty the browser cache and reopen the config ui and save your settings once more.

- Plugin cache issues

In rare cases new versions interfere with previous saved settings (e.g. saved station list).

If you have trouble updating or the device list does not update correctly after an update please try reinstall the plugin as stated above.
Furthermore it can help to remove any cached files for this plugin. Just delete the contents of the following directories:

Linux: `/var/lib/homebridge/eufysecurity/`

Windows: `$HOME$\.homebridge\eufysecurity\`

Depending on your method of installation for homebridge the paths can differ.

### Configuration issues

Sometimes after upgrading or installing the plugin after a previous version make the plugin unstable. You can reset the configuration by clicking on the "delete" icon when editing the setting of the plugin

![screenshot-192 168 86 159_8581-2021 10 18-12_33_40](./img/reset-config.jpeg)

### No station with serial number
If you get this kind of issue:

```
This plugin threw an error from the characteristic 'On': Unhandled error thrown inside write handler for characteristic: No station with serial number: TXXXXXXXXXX!. See https://git.io/JtMGR for more info.
````

It's because you're using a guest account with guest right. This will be fixed by giving admin rights through the Eufy App.

### Motion detection issues

Most of the time motion detection is not triggered because the security mode `home/away/night/custom` is configured incorrectly. You will need to enable `push notification` likes below : 

![Security Mode settings](./img/enable-push.jpeg)

### Push notification issues

In order to provide 2FA and Captcha Authentication the plugin provides a new config wizard through homebridge-ui in all versions above 2.0.0
This config ui establishes a new connection to the eufy servers which can in some cases interfere with the main connection of the plugin.
So if you experience issues with the push notifications please ensure that you have restarted the homebridge plugin every time after you opened the config wizard even if you didn't changed any settings.

### HOOBS

We don't support HOOBS atm, but some people manage to make it work on the 4.0.100. HOOBS UI doesn't support the new Wizard Onboarding process, you can't use Eufy Security Account with 2FA enabled.

```
{
    "platforms": [
        {
            "platform": "EufySecurity",
            "username": "******@*******.****",
            "password": "*******************",
            "enableDetailedLogging": 0,
            "enableCamera": false,
            "pollingIntervalMinutes": 5,
            "ignoreStations": "[]",
            "ignoreDevices": "[]"
        }
    ]
}
```

### SnapShot image is old

We're working mainly with battery camera. We think Eufy Security took the choice to avoid too much polling the camera to preserve their battery. That could explain you don't have the latest snapshot and or refreshed one every 10 sec. 

The newest versions of the plugin have configuration settings that let you choose the snapshot behaviour in more detail.

### LiveStream

We're sorry to hear that you've livestream issue. Unfortunately, we don't have any long-term solution to provide ATM. Livestream is highly depending of Eufy Security Cloud and your ISP.

Please retry multiple times, before opening an issue. You should at least having the spinner disappear and see the Eufy Security blank screen appear and after 10-30 sec the livestream as well. If after 20 times, it doesn't please open an issue.

Sometimes it can help by running this command
`sudo npm i ffmpeg-for-homebridge -g`

### Wired Doorbell

[from @dsjackson](https://github.com/samemory/homebridge-eufy-security/discussions/32#discussioncomment-1203911)
> Another data point to consider/Wired 2K doorbell/Curren Homebridge/...V 1.00-rc.0. Also receiving the "Not Responding" error. Tried re-installing, wizard re-setup, etc. No luck...But then re-tried and disabled Eufy Homebase and two cameras associated with that (which has native Homekit support anyway) via the plugin configuration options. Then...doorbell streaming worked. I have no idea if it was a refresh of the configuration or an actual conflict with Homebase.

### Unable to add camera/device to HomeKit - Changing from bridged to unbridged mode

In some cases it is possible that a device cannot be added through HomeKit. See [Bridged and Unbridged Mode and problems](https://github.com/homebridge-eufy-security/plugin/wiki/Bridged-and-Unbridged-Mode-and-Problems) for the cause and a solution to this problem.

### Unexpected HomeKit behaviour

We try to provide various customisation settings for our users to cover most use cases. As an example you can disable cameras and just use the devices as motion sensors.

However because of these options various glitches can occur in HomeKit (or Homebridge to be more precise). This will most likely happen if you switch from one setting to another. If you used a device as camera and then disabled the camera feature to use it as a motion sensor for example it can happen that you'll see a not functioning camera device nonetheless.

To repair this you can delete the cached accessory that was added by homebridge in the first place and force it to load the new accessory.

You can do this by accessing 'Homebridge Settings' via Homebridge-UI and look for the option 'Remove single cached accessory'. Then remove the device in question and add it again in HomeKit.