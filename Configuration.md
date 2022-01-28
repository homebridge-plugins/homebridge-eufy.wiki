
## If OTP has been enabled on your Eufy Account, it is mandatory to use the Homebridge UI plugin settings screen to configure the plugin. Otherwize, it is recommended (and easier).


## Required Settings
Add the following to your configuration file in the appropriate place. The following are the basic required fields.
```json
{
  "platform": "EufySecurity",
  "username": "************",
  "password": "************",
}
```
* ⚠️ The `"platform": "EufySecurity"` line **must not** be changed
* both `username` and `password` are required 

We recommend to [use Family/Guest Account](https://support.eufylife.com/s/article/Share-Your-eufySecurity-Devices-With-Your-Family) dedicated for the plugin instead of your current credential you're using for Eufy Security App. **You must set admin right and not guest rights.**

We recommend to [enable 2FA](https://support.eufylife.com/s/article/Two-Step-Verification-for-eufySecurity-App).

## Optional Settings
| Entry                  | Type   | Default | Explanation                                                                                                                     |
|------------------------|--------|---------|---------------------------------------------------------------------------------------------------------------------------------|
| `enableCamera`           | bool   | `false`   | Camera seen as Motion Sensor by default, enable this setting to transform as Camera                                             |
| `pollingIntervalMinutes` | number | `5`       | Polling Interval (in minutes)                                                                                                   |
| `CameraMaxLivestreamDuration` | number | `30`       | Camera Max Livestream Duration (in seconds)                                                                                                   |
| `enableDetailedLogging`  | number | `0`       | Becarefull Debug and Insane may contain credential and personnal information which could be use to login into your Eufy Account `(0:Normal/1:Debug/2:Insane)` |
| `ignoreStations`         | array  | `[]`      | Serial numbers of stations to ignore listed here and Devices attached to that station (separated by a
                            comma)                                                             |
| `ignoreDevices`          | array  | `[]`      | Serial numbers of devices to ignore listed here (separated by a
                            comma)                                                                                                  |
| `hkHome`                 | number | `1`       | Change how Home mode in the HomeKit security system is mapped to the modes in the Eufy App                                      |
| `hkAway`                 | number | `0`       | Change how Away mode in the HomeKit security system is mapped to the modes in the Eufy App                                      |
| `hkNight`                | number | `3`       | Change how Night mode in the HomeKit security system is mapped to the modes in the Eufy App                                     |
| `hkOff`                  | number | `63`      | Change how Off mode in the HomeKit security system is mapped to the modes in the Eufy App                                       |
| `country`          | string  | `US`      | Eufy Country selected during the install process (need to be changed under specific condition)                                                                                                   |

Here is Config JSON example

```json
{
    "platform": "EufySecurity",
    "username": "xxxxxxxxxxxxxxx",
    "password": "xxxxxxxxxxxxxxx",
    "enableCamera": true,
    "pollingIntervalMinutes": 30,
    "hkHome": 1,
    "hkAway": 0,
    "hkNight": 3,
    "hkOff": 63,
    "enableDetailedLogging": 0,
    "ignoreStations": [],
    "ignoreDevices": [],
    "country": "US",
    "CameraMaxLivestreamDuration": 30,
}
```
