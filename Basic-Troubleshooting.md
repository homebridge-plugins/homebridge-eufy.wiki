There does not yet exist a way to do systematic troubleshooting. However, we encourage you to isolate your issues into the smallest parts possible and come up with a way to test each issue. 

For example, if you have permissions trouble or errors installing npm, solve that problem first by using any error messages to search for solutions. Once that problem is solved, move onto the next problem.

## Debug Mode

Please enable debug into your config in Config UI X under Plugins > Homebridge Eufy Security > Settings. Under Advanced Settings, check the Enable Debug. Then restart Home Bridge.

Before publishing the log output please have a look, it might disclose some URL or ID which could be use against you. If you don't feel confident to publish it, please tell us within the issue ticket and we'll provide you a secured way.

After debuging and the team was able to resolve your issue (or not 👎 ), we recommend to modify your password. If it not the case, we encourage to [enable 2FA](https://support.eufylife.com/s/article/Two-Step-Verification-for-eufySecurity-App).

## Reset / Clear

Plugin cache persistent data used to work with temporary token related to your account. Sometimes it might help to clean this file. We developped a wizard to clean/reset everything related to this plugin. Under Plugins > Homebridge Eufy Security > Settings > Advanced Settings. At the bottom, you will find a Reset button. Click on it. You will get a new screen asking you to confirm. Click on red button Reset Everything.

![Advanced Settings](./img/reset.png)

### Sharing your Eufy Security Devices

Becareful to whom you provide shared access to your camera. We know it's can be really sensitive matter for you and us (we do have camera aswell). Sometimes, even with all the effort we're doing, we'll ask you if you would like to share access with us. In addition to that request we'll ask you to chat with us on [discord](https://discord.gg/hZqqTfjzet) so before doing any test, we'll make you aware. 

We'll provide you the email address that we're using for test by chat or within the case. Shared access should be provided only for time being of troubleshooting and should no longer than 2-3 hours.

**You can withdraw our access at any time.** Please find the related documentation to provide and withdraw access :

- Doc: [Share Your eufySecurity Devices With Your Family](https://support.eufylife.com/s/article/Share-Your-eufySecurity-Devices-With-Your-Family)
- Video: [Share Your eufySecurity Devices With Your Family](https://www.youtube.com/watch?v=9hud3LBu6JM)

## One more thing
Lastly, here is the [Homebridge Basic Troubleshooting](https://github.com/homebridge/homebridge/wiki/Basic-Troubleshooting/) which could help you aswell.