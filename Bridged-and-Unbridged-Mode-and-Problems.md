In some cases you may encounter problems when trying to add a device to HomeKit.

Usual this is caused when a device was already added through bridged mode and then is unbridged by setting the corresponding option in the configuration.

## What is bridged/unbridged?

These are technical terms and describe the way a device is added to HomeKit via a homebridge plugin.

### Bridged

If a device is bridged it is bundled with all other bridged devices within one homebridge instance. This for one means that you usually only have to add the homebridge bridge in HomeKit and all bridged devices will appear automatically by loading the plugin.

However this also can have negative effects. Like when a device is slow in responding it will prevent other devices from communicating and so slow down the whole homebridge instance. For this plugin this may be relevant when a camera is taking a snapshot for example. This process can take a few seconds depending on the used configuration and hardware. In this timeframe all other bridged devices can not communicate with HomeKit.

### Unbridged

Unbridged devices are decoupled from the other devices in a homebridge instance. So the negative effects described above will not happen.
However these devices will have to be added manually by the user by touching the '+' in HomeKit and choosing 'Add Device'.
All unbridged devices will usually use the same 8 digit code for connecting that is used by your homebridge instance (e.g. 123-45-678).

### What is a child bridge?

Child bridges is a feature in homebridge available in versions >1.3.0

This feature is generally the same as described above only that a whole homebridge instance is decoupled and can itself contain bridged devices. You can read more about this feature on the [homebridge-wiki](https://github.com/homebridge/homebridge/wiki/Child-Bridges).

## What's the problem?

Which mode you choose is up to you. However it is good to know that changing this setting after you've already set up your devices can cause issues in some cases.

Homebridge will internally store a cached device. If you unbridge an already existing device (e.g. that was bridged before) it is possible that you cannot add this device again in homebridge. After selecting 'Add Device' in HomeKit the device will just not be found.

### What's the solution?

If you encounter this problem and you can't add a device in HomeKit, you can follow these steps (This will most likely always be an unbridged device, since bridged devices will already be added automatically):

1. Login to your instance of homebridge-ui
2. Click on the three dots an select 'Homebridge Settings'
![Bildschirmfoto 2022-06-15 um 20 04 31](https://user-images.githubusercontent.com/22128659/173894910-3cf8bf94-c324-4bb0-9cd3-170c1e29de61.png)

3. Scroll down and select 'Unpair Bridges / Cameras / TVs / External Accessories' under the 'Reset' category.
![Bildschirmfoto 2022-06-15 um 20 06 33](https://user-images.githubusercontent.com/22128659/173895243-bfcc0681-2177-4d54-8061-dbd34b872565.png)

4. Look for the device that's causing issues and remove it from the list. This will unpair it from homebridge and you should be able to add it again via HomeKit.
![Bildschirmfoto 2022-06-15 um 20 08 41](https://user-images.githubusercontent.com/22128659/173895603-0547d5a5-34da-4b3b-a85a-52b97ca7b693.png)

