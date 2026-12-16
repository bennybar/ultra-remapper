# Ultra2 Remapper
 
Remap the buttons on the Samsung Galaxy Watch Ultra 2 (Wear OS; tested on SM-L715F only) to media controls or any app:
 
- **Action button:** single press, double press and long press, each mapped separately
- **Bottom button:** long press (a short press still goes Back)
- **Original (Samsung)** is available for every gesture, keeping Samsung's own behaviour for that gesture
- **Pass-through apps:** the bottom button behaves as stock in the apps you pick (Samsung Health by default, so workout controls keep working)
 
The emergency siren (hold the Action button 5–6 s) keeps working.
 
**Contents:** [How it works](#how-it-works) · [What you need](#what-you-need) · [Setup](#setup) · [Choose your actions](#choose-your-actions) · [Troubleshooting](#troubleshooting) · [Updating](#updating) · [Restore or uninstall](#restore-or-uninstall) 

## How it works
 
### Action button
 
The Action button never delivers key events to apps or accessibility services. Instead, the system starts the service named in the global setting `setting_action_button_press` (by default Samsung Health's workout launcher). It passes `ACTION_KEY_EVENT` extras: `2` = single click, `5` + `ACTION_KEY_COUNT=2` = double press, `3` = long press.
 
Ultra2 Remapper provides that service and performs whatever you've assigned to each gesture in its settings screen.
 
For a gesture set to Original, the press is forwarded to Samsung Health's handler with the same extras, as if the system had sent it.
 
### Bottom button
 
The bottom button has no such setting: its long press is hard-wired to Samsung Wallet in the framework. It does deliver key events (`KEYCODE_STEM_PRIMARY`) to accessibility services, so Ultra2 Remapper's accessibility service intercepts that key. A short press is passed on as Back; a 500 ms hold runs your mapping. Samsung Wallet still opens underneath, because the system launches it before the service sees the key. Pressing Back from an app opened this way returns to the watch face rather than to Wallet.
 
The service subscribes to no accessibility events (key filtering only), so it doesn't wake for screen changes and costs essentially no battery.
 
When you press the bottom button, the service checks which app is on screen (a one-off lookup, no event subscription). If that app is on your pass-through list, or the bottom long press is set to Original, the press goes through untouched.
 
## What you need
 
- A computer with **adb 30.0.0 or newer**. It is part of Google's [SDK Platform-Tools](https://developer.android.com/tools/releases/platform-tools). Check with `adb version`.
- The watch and the computer on the **same Wi-Fi network**.
- The APK from the [Releases page](https://github.com/bennybar/ultra-remapper/releases). The commands below assume it is named `ultra-remapper.apk`, so make sure to rename/match the downloaded release apk, and that the file is in the folder your terminal is open in.
 
You only need the computer for setup. The remapping then runs on the watch by itself.
 
## Setup
 
### 1. Turn on debugging on the watch
 
Menu names can vary slightly between One UI versions.
 
1. Connect to Wi-Fi in **Settings → Connection → Wi-Fi**.
2. Go to **Settings → About watch → Software information** and tap **Software version** five times. **Developer options** now appears in Settings.
3. In **Developer options**, turn on **ADB debugging** and **Wireless debugging**. If asked, allow debugging on this network.
 
### 2. Pair and connect
 
> **The watch shows two different ports.** The IP address is the same, but pairing and connecting each use their own port.
>
> | Command | Where to find its port |
> |---|---|
> | `adb pair` | **Wireless debugging → Pair new device** |
> | `adb connect` | The main **Wireless debugging** screen |
 
1. On the watch, open **Developer options → Wireless debugging → Pair new device**. Keep that screen open and run this with the IP address and port it shows:
   ```
   adb pair <watch-ip>:<pairing-port>
   ```
   Enter the pairing code from the watch when asked.
2. Go back to the main **Wireless debugging** screen and use the port shown **there**:
   ```
   adb connect <watch-ip>:<connection-port>
   ```
3. Check the connection:
   ```
   adb devices
   ```
   The watch should be listed as `device`. If not, see [Troubleshooting](#troubleshooting).
 
For example, if the pairing screen shows `192.168.1.50:37123` and the main screen shows `192.168.1.50:41567`:
 
```
adb pair 192.168.1.50:37123
adb connect 192.168.1.50:41567
```
 
### 3. Install the app
 
```
adb install ultra-remapper.apk
```
 
### 4. Set up the Action button
 
Route the button to Ultra2 Remapper:
 
```
adb shell settings put global setting_action_button_press com.bennybar.ultraremapper/com.bennybar.ultraremapper.ActionButtonService
```
 
Allow the app to open other apps from the background (needed for "open app" actions on this button):
 
```
adb shell appops set com.bennybar.ultraremapper SYSTEM_ALERT_WINDOW allow
```
 
Check that the first command worked:
 
```
adb shell settings get global setting_action_button_press
```
 
It should print `com.bennybar.ultraremapper/com.bennybar.ultraremapper.ActionButtonService`.
 
### 5. Set up the bottom button (optional)
 
Skip this if you only want the Action button.
 
On the watch, go to **Settings → Accessibility → Installed apps → Ultra2 Remapper** and turn it on.
 
<details>
<summary>Or enable it with adb</summary>
 
This **replaces** any other enabled accessibility services, so read the current list first:
 
```
adb shell settings get secure enabled_accessibility_services
```
 
If it prints `null` or nothing, run:
 
```
adb shell settings put secure enabled_accessibility_services com.bennybar.ultraremapper/com.bennybar.ultraremapper.BottomButtonService
adb shell settings put secure accessibility_enabled 1
```
 
If it lists other services you want to keep, put them in the first command too, joined with `:`.
 
</details>
 
### 6. Turn debugging back off
 
Once the buttons work, turn off **Wireless debugging** and **ADB debugging** on the watch. The app doesn't need them to run.
 
## Choose your actions
 
Open **Ultra2 Remapper** on the watch and pick an action for each gesture: open an app, play/pause, next or previous track, volume up/down, Original (Samsung), or nothing.
 
Set every gesture yourself after installing. Some defaults open a specific app, and the button does nothing if that app isn't on your watch.
 
Under **Bottom Button → Pass-through apps**, pick the apps where the bottom button should behave as stock.
 
## Troubleshooting
 
| Problem | What to try |
|---|---|
| `adb connect` is refused or times out | Use the port from the main **Wireless debugging** screen, not the one from **Pair new device**. Ports can change, so read it again if you turned Wireless debugging off and on. |
| `adb pair` fails | Keep the **Pair new device** screen open while you run it. If you reopen the screen, use the new code and port. |
| Neither command reaches the watch | Check that both devices are on the same Wi-Fi. Office and campus networks often block devices from reaching each other; a phone hotspot usually gets around that. |
| Still can't connect | Turn **Wireless debugging** off and on, run `adb kill-server`, then `adb start-server`, and connect again. |
| `more than one device/emulator` | Name the watch in each command: `adb -s <watch-ip>:<connection-port> install ultra-remapper.apk` |
| The Action button still does Samsung's action | Repeat [step 4](#4-set-up-the-action-button). Changing the Action button in Samsung's settings overwrites it. |
| An "open app" action does nothing | Check that the app is installed on the watch, then run the `appops` command in [step 4](#4-set-up-the-action-button) again. |
| The bottom button isn't remapped | Check that the accessibility service is on ([step 5](#5-set-up-the-bottom-button-optional)), and that the app on screen isn't a pass-through app. |
 
## Updating
 
Connect as in [step 2](#2-pair-and-connect), then install over the old version:
 
```
adb install -r ultra-remapper.apk
```
 
Afterwards, check that the accessibility service is still enabled if you use the bottom button.
 
## Restore or uninstall
 
Give the Action button back to Samsung:
 
```
adb shell settings put global setting_action_button_press com.samsung.android.wear.shealth/com.samsung.android.wear.shealth.service.ActionButtonService
```
 
To restore the bottom button, turn off Ultra2 Remapper in **Settings → Accessibility → Installed apps**.
 
To remove the app, restore the Action button first so it doesn't point to an app that is gone, then run:
 
```
adb uninstall com.bennybar.ultraremapper
```
 
## License
 
GPL-3.0. See [LICENSE](LICENSE).
 
