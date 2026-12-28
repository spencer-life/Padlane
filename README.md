<p align="center">
  <img src="images/header.png" width="100%" alt="Padlane — DualShock 4 for Windows">
</p>

<p align="center">
  <strong>Check your battery, spot connection drops, and measure stick drift.</strong><br>
  Native input by default. No account or extra drivers.
</p>

<p align="center">
  <a href="https://github.com/spencer-life/Padlane/releases/download/v1.1.1/Padlane-1.1.1-Setup-x64.exe"><img src="images/download.png" width="260" alt="Download Padlane 1.1.1 for Windows x64 (.exe)"></a>
</p>

<p align="center">
  <a href="https://github.com/spencer-life/Padlane/releases/latest">v1.1.1 (x64)</a> ·
  <a href="https://github.com/spencer-life/Padlane/releases/download/v1.1.1/Padlane-1.1.1-Portable-x64.zip">Portable ZIP</a> ·
  <a href="https://github.com/spencer-life/Padlane/releases/download/v1.1.1/Quick-start.txt">Quick start</a>
</p>

![Padlane dashboard showing a connected DualShock 4, battery estimate, report rate and both stick previews](images/padlane.png)

<p align="center">
  <a href="images/connection.png"><img src="images/connection.png" width="32%" alt="Connection history and recent interruptions"></a>
  <a href="images/live-inputs.png"><img src="images/live-inputs.png" width="32%" alt="Live button, trigger and stick tester"></a>
  <a href="images/tuning.png"><img src="images/tuning.png" width="32%" alt="Stick deadzones and response curves"></a>
</p>

## Connect your DualShock 4

Padlane works with **DualShock 4 v1 and v2**. Run the [Windows installer](https://github.com/spencer-life/Padlane/releases/download/v1.1.1/Padlane-1.1.1-Setup-x64.exe) or extract the entire portable ZIP and open `Padlane.exe`. Windows may show an unknown publisher warning because the builds are unsigned. You can check your download against the [SHA-256 checksums](https://github.com/spencer-life/Padlane/releases/download/v1.1.1/SHA256SUMS.txt).

- **USB** — Plug in a Micro-USB data cable. A charge-only cable can light up the pad without sending input.
- **Bluetooth** — Unplug the controller and switch it off. Hold **SHARE + PS** until the light flashes rapidly. In Windows, choose **Add device → Bluetooth → Wireless Controller**.

Open **Live inputs** and move both sticks. You can also choose **Try demo** to explore without a controller.

## Monitor your connection

<img src="images/overlay.png" width="292" alt="The in-game overlay showing Bluetooth, 15% battery and 218 reports per second">

If your game already recognizes the controller, leave **Native mode** on. Padlane monitors the pad without converting input to Xbox controls or changing your Steam settings.

1. **Before a match**, open **Connection → Reset session** to start a fresh timer.
2. **While playing**, choose **Show overlay** to see the connection, available charge and report rate while Padlane is minimized. Use borderless or windowed mode if fullscreen hides it.
3. **Afterward**, check the last minute of report timing and the session totals. A disconnect or a gap of 250 ms or more counts as an interruption. The chart shows what reached Padlane. It cannot confirm what the game received.

## Check for stick drift

Set the controller on a desk and select **Tuning → Measure drift**. Leave both sticks alone for three seconds. Compare the white ring (physical input) with the green dot (tuned response) and save a profile for each game.

**In Native mode, tuning is a preview.** Apply the suggested deadzones in the game itself.

## Common questions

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

Check that the game supports a DualShock 4 directly. Close other controller tools and check your launcher’s input settings. If **Connection** shows **Enhanced Bluetooth**, hold **PS** until the light goes out, then press **PS** again and check for **Basic Bluetooth**.

</details>

<details>
<summary><strong>Which file should I download?</strong></summary>

Choose **Setup** for a regular installation. If Microsoft Edge WebView2 is missing, the installer can download it. The **portable ZIP** needs WebView2 already installed. Quit Padlane from the tray before upgrading.

This repository contains the guide and Windows releases. GitHub’s automatic source archives contain only documentation and illustrations.

</details>
