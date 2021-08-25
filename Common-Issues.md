You will find some solution provided by the community.

Please have a try before opening an issue to us.

***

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

### LiveStream

Sometimes it can help by running this command
`sudo npm i ffmpeg-for-homebridge -g`

### Wired Doorbell

[from @dsjackson](https://github.com/samemory/homebridge-eufy-security/discussions/32#discussioncomment-1203911)
> Another data point to consider/Wired 2K doorbell/Curren Homebridge/...V 1.00-rc.0. Also receiving the "Not Responding" error. Tried re-installing, wizard re-setup, etc. No luck...But then re-tried and disabled Eufy Homebase and two cameras associated with that (which has native Homekit support anyway) via the plugin configuration options. Then...doorbell streaming worked. I have no idea if it was a refresh of the configuration or an actual conflict with Homebase.

