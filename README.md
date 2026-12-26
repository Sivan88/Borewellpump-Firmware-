# Borewell pump controller - OTA firmware

This repository holds firmware images for the borewell pump and tank controller
(ESP32-S3-N16R8 board: 16 MB flash, 8 MB PSRAM). Each version is published as a
GitHub Release. The source code is not kept here.

## Dashboard

The pump and tank dashboard is `index.html` in this repo. With GitHub Pages turned on it runs at
https://sivan88.github.io/Borewellpump-Firmware-/ . It holds no passwords: you type the broker login
when you connect, and the page never stores the password.

## What is in each release

| File | Use |
| --- | --- |
| `BorewellController-<version>.bin` | App image. The board downloads this for over-the-air (OTA) updates. |
| `BorewellController-<version>-full-flash.bin` | Bootloader + partition table + app in one image, for the first flash over USB. |
| `SHA256SUMS.txt` | SHA-256 of every file in the build. |

The .bin files hold no passwords or keys. WiFi, broker login and other settings
are entered on the board's setup page and stay in the board's own flash (NVS).

## First flash (USB, once)

The first flash must be done over USB with the full-flash image, because it
writes the 16 MB partition table:

```
esptool --chip esp32s3 --port COMx write-flash 0x0 BorewellController-1.2.0-full-flash.bin
```

## OTA update from the dashboard

1. Open the release for the version you want and copy the link of
   `BorewellController-<version>.bin` (right-click > Copy link). It looks like
   `https://github.com/Sivan88/Borewellpump-Firmware-/releases/download/1.2.0/BorewellController-1.2.0.bin`
2. In the dashboard's firmware panel, enter the version, paste the link and paste
   the SHA-256 of the app image from `SHA256SUMS.txt`.
3. The board downloads the image, checks the SHA-256 and installs it only when the
   pump is stopped and outside the fill window. If the new firmware fails its
   self-test, the board rolls back to the previous version.

## Versions

| Version | Notes |
| --- | --- |
| 1.2.0 | First build for the ESP32-S3-N16R8 (16 MB). Compiled, not yet run on hardware. |
