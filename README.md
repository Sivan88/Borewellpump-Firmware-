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
esptool --chip esp32s3 --port COMx write-flash 0x0 BorewellController-1.2.2-full-flash.bin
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

## How releases are made (automatic)

A GitHub Action (`.github/workflows/release-firmware.yml`) makes each release.
Each build is pushed as text into a folder `firmware/<version>/`:

| File | Use |
| --- | --- |
| `BorewellController-<version>.bin.b64` | App image as base64 text (required). |
| `BorewellController-<version>-full-flash.bin.b64` | Full-flash image as base64 text (optional). |
| `SHA256SUMS.txt` | SHA-256 of the decoded `.bin` files (required). |
| `NOTES.md` | Release notes; the first line is the title (optional). |

On push, the Action decodes the `.bin` files, checks every SHA-256 and creates the
release with tag `<version>` (no `v`), with the `.bin` files and `SHA256SUMS.txt`
attached. If a hash does not match, nothing is released and the run shows an error.
A version that already has a tag is skipped and never changed. A version with a `-`
in it, such as `0.0.1-test`, becomes a pre-release and is never marked Latest.

## Broker keep-alive (automatic)

EMQX stops a Serverless deployment after 30 days with no client connections. Until
the board is online, a GitHub Action (`.github/workflows/emqx-keepalive.yml`) keeps
the deployment in use. On the 1st and 16th of each month at 03:17 UTC (07:17 Dubai),
and whenever you press Run workflow, it connects to the broker over TLS (port 8883)
and exchanges messages on two topics for 60 seconds, so the traffic shows on EMQX's
metrics:

- a pinger publishes a ping to `farm/tvl1/keepalive/ping` once a second;
- a responder answers each ping on `farm/tvl1/keepalive/pong`;
- the pinger counts the pongs, and the run passes if at least 90 % come back.

All messages are QoS 1, not retained, and carry the run's id. The run's summary
shows how many pings and pongs went through. The controller and the dashboard do
not subscribe to these topics, so they ignore them.

All clients log in as their own EMQX user, `keepalive`, which may only publish and
subscribe under `farm/tvl1/keepalive/#`. The password is kept only as the repository
secret `EMQX_KEEPALIVE_PASSWORD`; it is never in this repo and never printed in the
logs.

Setup, once:

1. In EMQX, add the user `keepalive` (Access Control > Authentication) and two
   authorization rules for it on topic `farm/tvl1/keepalive/#`: Publish, Allow and
   Subscribe, Allow.
2. In this repo, add the secret `EMQX_KEEPALIVE_PASSWORD` (Settings > Secrets and
   variables > Actions > New repository secret).
3. Open Actions > EMQX keep-alive > Run workflow, and check that the run is green.

A failed run shows a red mark in the Actions tab, and GitHub emails the repo owner.
GitHub pauses scheduled workflows in a public repo after 60 days with no activity
in the repo. To stop that, each run has a second job, `stay-enabled`, that asks
GitHub's API to keep this workflow enabled, which resets the 60-day count. It
needs only the built-in token with `actions: write` for that job, and it adds no
commits. If the schedule is ever paused anyway, the Actions tab shows a button to
turn it back on.

## Versions

| Version | Notes |
| --- | --- |
| 1.2.0 | First build for the ESP32-S3-N16R8 (16 MB). Compiled, not yet run on hardware. |
