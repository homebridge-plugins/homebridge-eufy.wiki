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

### Configuration issues

Sometimes after upgrading or installing the plugin after a previous version make the plugin unstable. You can reset the configuration by clicking on the "delete" icon when editing the setting of the plugin

![screenshot-192 168 86 159_8581-2021 10 18-12_33_40](https://user-images.githubusercontent.com/3996456/137715034-a85c79be-4aa6-43fa-968a-8414261eb502.png)

### No station with serial number
If you get this kind of issue:

```
This plugin threw an error from the characteristic 'On': Unhandled error thrown inside write handler for characteristic: No station with serial number: TXXXXXXXXXX!. See https://git.io/JtMGR for more info.
````

It's because you're using a guest account with guest right. This will be fixed by giving admin rights through the Eufy App.

### Motion detection issues

Most of the time motion detection is not triggered because the security mode `home/away/night/custom` is configured incorrectly. You will need to enable `push notification` likes below : 

![Security Mode settings](https://user-images.githubusercontent.com/3996456/133282369-9f158b52-3f11-4475-85bf-a0ef3d7ee688.jpeg)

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

### LiveStream

We're sorry to hear that you've livestream issue. Unfortunately, we don't have any long-term solution to provide ATM. Livestream is highly depending of Eufy Security Cloud and your ISP.

Please retry multiple times, before opening an issue. You should at least having the spinner disappear and see the Eufy Security blank screen appear and after 10-30 sec the livestream as well. If after 20 times, it doesn't please open an issue.

Sometimes it can help by running this command
`sudo npm i ffmpeg-for-homebridge -g`

### Wired Doorbell

[from @dsjackson](https://github.com/samemory/homebridge-eufy-security/discussions/32#discussioncomment-1203911)
> Another data point to consider/Wired 2K doorbell/Curren Homebridge/...V 1.00-rc.0. Also receiving the "Not Responding" error. Tried re-installing, wizard re-setup, etc. No luck...But then re-tried and disabled Eufy Homebase and two cameras associated with that (which has native Homekit support anyway) via the plugin configuration options. Then...doorbell streaming worked. I have no idea if it was a refresh of the configuration or an actual conflict with Homebase.

