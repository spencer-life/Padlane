# Padlane

A DualShock 4 companion for Windows x64. See which controllers are connected, check battery and charging status when available, and track gaps in input during a match.

## [Download Padlane for Windows](https://github.com/spencer-life/Padlane/releases/latest)

Under **Assets**, choose **Setup-x64.exe** for a normal installation. For a portable copy, choose **Portable-x64.zip**, extract the whole ZIP and open **Padlane.exe**. The installer can download Microsoft Edge WebView2 if it is missing. The downloads are unsigned, so Windows may show an unknown publisher warning. You can compare the SHA-256 of your download with **SHA256SUMS.txt**.

This repository contains the guide and Windows releases. GitHub’s automatic source archives contain only the guide.

## Connect a controller

- **USB** — Use a Micro-USB cable that supports data.
- **Bluetooth** — Unplug the controller and turn it off. Hold **SHARE + PS** until the light flashes quickly. In Windows Bluetooth settings, add **Wireless Controller**.
- Check **Overview** and move both sticks in **Live inputs**. If Padlane reports that it cannot open the controller, close other controller tools and reconnect it.

Basic Bluetooth reports omit battery and charging data. A dash means the reading is unavailable. Use USB to check the charge. Enhanced Bluetooth can also provide these readings.

## Before a match

Leave **Native mode** on if your game already recognizes the controller. Padlane monitors reports without translating them to Xbox input. It installs no drivers and leaves Steam and game settings unchanged.

In **Connection**, choose **Reset session** and optionally **Show overlay**. Use borderless or windowed mode if fullscreen hides the overlay. After the match, review interruptions and disconnects. These readings describe what reached Padlane. They cannot tell you what a game received.

## Tune the sticks

Set the controller down, open **Tuning → Measure drift**, and leave the sticks alone for three seconds. Review the suggested deadzones. In Native mode, tuning is a preview. Apply the deadzones in your game.

See **Quick-start.txt** in the release for profiles, optional game output, and troubleshooting.
