How to install the LibreRemotePlay desktop app.
LibreRemotePlay is easy to install. Just download the latest version for your platform and you are ready to use it.

[Download the latest LibreRemotePlay executable](https://github.com/PiterWeb/LibreRemotePlay/releases/latest/)

### Windows
Download the latest LibreRemotePlay executable and run it. You will be asked to install ViGEm Bus. If you want to stream your game just click on the install button and follow the steps. In the case you don't want to stream your game just click on the cancel button. You can install ViGEm Bus later by going to the settings menu on the APP.

### Linux
Download the latest LibreRemotePlay executable and run it. In linux the default browser is also needed and it is recommended to be based in Chromium due to LibreRemotePlay in Firefox can not do some things related to streaming.

#### Execute in Linux

When you run LibreRemotePlay you will need to be sure to:

- If you have issues with the gamepad try to run the app with 'sudo' (but this way is not recommended because it causes that the default browser doesn't open automatically).

- Have a compatible default web browser, any chromium based browser up to date should work. (Firefox based browsers might have worse performance but you can try them also)

- Your user has read/write permissions for /dev/input/event/* and uinput devices
    - Example in Debian:
      ```sh
      sudo usermod -aG input $USER
      ```
- Uinput module enabled
    - Check if it is loaded:
      - Example in Debian:
          ```sh
          lsmod | grep uinput
          ```
    - Load the module:
      - Example in Debian:
          ```sh
          sudo modprobe uinput
          ```
#### ⚠️ Common issues in  Linux

- White (blank) window: There are evidences that this might be caused because your system doesn't have gstreamer, try to install to resolve the error. 

***

### Browser
In case you want to use the browser version of LibreRemotePlay you can do it by going to [libreremoteplay-client.vercel.app](https://libreremoteplay-client.vercel.app/).