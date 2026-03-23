If you're having trouble with the plugin, this page will help you gather the information needed to diagnose the issue. Start by enabling debug logging, then isolate each problem one at a time — solve the first error before moving onto the next.

## Enable Logging

The first thing to do if you have trouble with the plugin, is to enable debug messages. This will tell the plugin to write a lot more data about the underlying processes into the homebridge log. You'll find the setting in 'Plugin Settings':

1. Go to `Having a bug?`
<img width="746" alt="Diagnostics Menu" src="https://github.com/user-attachments/assets/9c418f53-90dc-47da-b07a-07bc77a8db57" />


2. Read carefully the notice and `proceed`

3. Enable DEBUG MODE
<img width="727" alt="image" src="https://github.com/homebridge-plugins/homebridge-eufy-security/assets/3996456/80b484af-b051-4913-ad27-9aa25cd7af55">

4. Reboot Homebridge

5. Reproduce your issue

6. Collect Logs
<img width="727" alt="image" src="https://github.com/homebridge-plugins/homebridge-eufy-security/assets/3996456/dd7a5932-4d0c-42df-9388-148671e69829">


**Caution**: The `eufy-security-client` library tends to write a *LOT* of data into the logs. If you stream regularly this can accumulate up to several hundred mb in minutes.

**Caution again**: Log files may contain sensitive data, like cloud snapshot urls, login tokens, and so on. After finishing debugging and the team was able to resolve your issue (or not 👎 ), we recommend to modify your password. We also encourage to [enable 2FA](https://support.eufylife.com/s/article/Two-Step-Verification-for-eufySecurity-App).

_Notice:_ There is another debug mode for the individual ffmpeg processes. See [Streaming](https://github.com/homebridge-plugins/homebridge-eufy-security/wiki/Streaming-Settings#advanced-video-config-settings-explained) for more detail.

| log file | Description |
|----------|-------------|
| plugin-security.log | All messages relating to the plugin. |
| plugin-lib.log | This file contains information about the `eufy-security-client` library. |
| plugin-ffmpeg.log | All messages relating to the `ffmpeg` process used for stream. |
| configui-server.log | This file contains information about the login process and the behaviour of the config ui screen. |
| configui-lib.log | This file contains information about the `eufy-security-client` library of the config ui screen. |

_All log files are rotated daily. So if you see a `****.log.0` file that is the file from yesterday._

## Reset / Clear

Apart from log files the plugin stores some additional information like login tokens in its storage path. If you need to remove everything in this directory, you can use the button in the 'Plugin Settings'.

<img width="729" alt="image" src="https://github.com/homebridge-plugins/homebridge-eufy-security/assets/3996456/9e48eed6-e05f-46e3-b397-bf1aaf69ed2c">


## Sharing your Eufy Security Devices

Be careful to whom you provide shared access to your camera. We know it can be a really sensitive matter for you and us (we do have cameras as well). Sometimes, even with all the effort we're doing, we'll ask you if you would like to share access with us. In addition to that request we'll ask you to chat with us on [discord](https://discord.gg/hZqqTfjzet) so before doing any test, we'll make you aware. 

We'll provide you the email address that we're using for test by chat or within the issue. Shared access should be provided only for time being of troubleshooting and should last no longer than 2-3 hours.

**You can withdraw our access at any time.** Please find the related documentation to provide and withdraw access :

- Doc: [Share Your eufySecurity Devices With Your Family](https://support.eufylife.com/s/article/Share-Your-eufySecurity-Devices-With-Your-Family)
- Video: [Share Your eufySecurity Devices With Your Family](https://www.youtube.com/watch?v=9hud3LBu6JM)