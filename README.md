<p align="center">
  <img src="images/header.png" width="100%" alt="Padlane — DualShock 4 for Windows">
</p>

<p align="center">
  <strong>Check your battery, spot connection drops, and calibrate each stick.</strong><br>
  No account required. Native mode works without extra drivers.
</p>

<p align="center">
  <a href="https://github.com/spencer-life/Padlane/releases/download/v1.3.0/Padlane-1.3.0-Setup-x64.exe"><img src="images/download.png" width="260" alt="Download Padlane 1.3.0 for Windows x64 (.exe)"></a>
</p>

<p align="center">
  <a href="https://github.com/spencer-life/Padlane/releases/latest">v1.3.0 (x64)</a> ·
  <a href="https://github.com/spencer-life/Padlane/releases/download/v1.3.0/Padlane-1.3.0-Portable-x64.zip">Portable ZIP</a> ·
  <a href="https://github.com/spencer-life/Padlane/releases/download/v1.3.0/Quick-start.txt">Quick start</a>
</p>

![Padlane dashboard showing a connected DualShock 4, battery estimate, report rate and both stick previews](images/padlane.png)

<p align="center">
  <a href="images/connection.png"><img src="images/connection.png" width="32%" alt="Connection history and recent interruptions"></a>
  <a href="images/live-inputs.png"><img src="images/live-inputs.png" width="32%" alt="Live button, trigger and stick tester"></a>
  <a href="images/tuning.png"><img src="images/tuning.png" width="32%" alt="Stick deadzones and response curves"></a>
</p>

## Connect your DualShock 4

Padlane supports **DualShock 4 v1 and v2** on Windows x64. Run the [installer](https://github.com/spencer-life/Padlane/releases/download/v1.3.0/Padlane-1.3.0-Setup-x64.exe) or extract the entire portable ZIP and open `Padlane.exe`. The builds are unsigned, so Windows may show an unknown publisher warning. You can [verify your download](https://github.com/spencer-life/Padlane/releases/download/v1.3.0/SHA256SUMS.txt) with SHA-256.

- **USB** · Plug in a Micro-USB data cable. A charge-only cable can light up the pad without sending input.
- **Bluetooth** · Unplug the controller and turn it off. Hold **SHARE + PS** until the light flashes rapidly. In Windows, choose **Add device → Bluetooth → Wireless Controller**.

Open **Live inputs** and move both sticks. Choose **Try demo** to explore without a controller.

## Choose how to play

| Feature | Native mode · default | PlayStation Output · optional |
| --- | --- | --- |
| What the game sees | Your physical controller | One virtual USB DualShock 4 |
| Stick tuning | Preview in Padlane | Applied to game input |
| Extra drivers | None | ViGEmBus and HidHide |
| While playing | Padlane is optional for monitoring | Keep Padlane running with **PS4 active** |

## Calibrate each stick

For a quick check, put the pad on a desk and choose **Tuning → Measure drift**. For a full test, close the game and open **Tuning → Calibrate sticks**.

1. Leave both sticks untouched for three seconds.
2. Push both sticks to the edge in the direction shown. Lift each thumb when you see **Let go now**. Follow all four prompts.
3. In **Summary**, compare the resting peak with the peak after release. Open either stick’s tab to see how it moved at the edge and where it settled.
4. Apply only the changes you want. A green dot at the center and **Tuned** values of **0.00 / 0.00** after release mean the profile filtered that reading.

A little sideways movement while holding up can still appear on X. The deadzone works near the center. Padlane measures a brief bounce past center separately so it won’t inflate the suggested deadzone.

## Use PlayStation Output

This mode sends tuned sticks, triggers, button mappings and touchpad clicks to a virtual DualShock 4. The game decides which button icons to show. In-game rumble, motion and touch gestures aren’t forwarded.

<details>
<summary><strong>First-time setup · drivers and controller visibility</strong></summary>

1. Close the game and other controller mappers. For a Steam game, disable Steam Input for that game. Leave just the controller you’re setting up connected.
2. Open **Game output**, turn off **Native mode** and select **PlayStation**. Padlane checks for both drivers. It installs neither. Use the publisher’s [ViGEmBus release](https://github.com/nefarius/ViGEmBus/releases/tag/v1.22.0) and [HidHide release](https://github.com/nefarius/HidHide/releases/tag/v1.5.230.0) if needed. ViGEmBus is [retired](https://docs.nefarius.at/projects/ViGEm/End-of-Life/) and no longer receives fixes. Restart Windows after installing HidHide.
3. Use **Find Padlane.exe** to locate your copy. In **HidHide → Applications**, add that executable **before hiding the controller**. Leave inverse cloaking off. Keep the game, Steam and other mappers out of this list.
4. In **Devices**, identify your physical pad by disconnecting and reconnecting it. Select only that physical connection, enable device hiding, close the client and reconnect the pad. USB and Bluetooth have separate entries. Leave the virtual pad visible. See the [HidHide setup guide](https://docs.nefarius.at/projects/HidHide/Simple-Setup-Guide/).
5. In Padlane, select **Check again → Start output**, then confirm the controller and profile. Open **Windows controller test**. Expect one **Wireless Controller**. Check a button press and release in **Properties → Test**. If you see zero or two pads, stop output and review HidHide before playing.

</details>

**Before each game**, connect the pad and look for **PS4 active**. If needed, choose **Game output → PlayStation → Start output** and confirm. When you see **Sending tuned input**, minimize Padlane and launch the game. Test offline first. If the game reports a conflict, stop output.

**After a disconnect or restart**, check the connection and start output again. **Raw input** and **Tuned preview** change only the display. Active PlayStation Output uses your saved tuning in either view.

## Monitor your connection

<img src="images/overlay.png" width="292" alt="The in-game overlay showing Bluetooth, 15% battery and 218 reports per second">

If your game already recognizes the controller, leave **Native mode** on. Padlane monitors the pad without converting input to Xbox controls or changing your Steam settings.

1. **Before a match**, open **Connection → Reset session** to start a fresh timer.
2. **While playing**, choose **Show overlay** to see the connection, available charge and report rate while Padlane is minimized. Use borderless or windowed mode if fullscreen hides it.
3. **Afterward**, check the last minute of report timing and the session totals. A disconnect or a gap of 250 ms or more counts as an interruption. The chart shows what reached Padlane. It cannot confirm what the game received.

## Common questions

<details>
<summary><strong>What needs to stay open while I play?</strong></summary>

For PlayStation Output, keep Padlane running. Turn on **Settings → Close to system tray** to keep it running when you click **X**. The two Windows drivers work in the background. You can close the HidHide configuration window. Quitting Padlane stops the virtual controller. HidHide keeps the physical connection hidden until you unhide it.

</details>

<details>
<summary><strong>How do I switch back to direct input?</strong></summary>

Close the game, stop output, unhide your physical controller in **HidHide → Devices** and reconnect it. Turn **Native mode** on in Padlane. If you move a portable copy, update the allowed path in HidHide before using PlayStation Output again.

</details>

<details>
<summary><strong>Why can’t Padlane open my controller?</strong></summary>

Another app may have exclusive access. Close other controller tools, reconnect the pad and choose **Pairing guide → Scan again**.

</details>

<details>
<summary><strong>Why is there a dash instead of a battery percentage?</strong></summary>

Basic Bluetooth reports omit battery and charging data. Connect a USB data cable to check the charge. Padlane can also show these readings when enhanced Bluetooth reports are already active.

</details>

<details>
<summary><strong>What if Padlane sees the controller but my game doesn’t?</strong></summary>

For PlayStation Output, confirm **PS4 active** and look for exactly one controller in **Windows controller test**. In Native mode, unhide the controller if needed and check that the game supports a DualShock 4. If **Connection** shows **Enhanced Bluetooth** in Native mode, hold **PS** until the light goes out, then reconnect with **PS** and check for **Basic Bluetooth**.

</details>

<details>
<summary><strong>Which file should I download?</strong></summary>

Choose **Setup** for a regular installation. If Microsoft Edge WebView2 is missing, the installer can download it. The **portable ZIP** needs WebView2 already installed. Quit Padlane from the tray before upgrading.

This repository contains the guide and Windows releases. GitHub’s automatic source archives contain only documentation and illustrations.

</details>
