<p align="center"><img src="logo.png" width="96" alt="AirDropX"></p>

<h1 align="center">AirDropX</h1>
<p align="center">Grab it here. Drop it there.<br>Private, local file transfer between Windows and Android, with a hand gesture.</p>

<p align="center"><a href="../../releases/latest"><b>Download the latest release</b></a></p>

---

## Download

| Platform | File | |
|---|---|---|
| Windows 10/11 (64-bit) | `AirDropX-windows-x64.zip` | Unzip anywhere, run `airdropx.exe` |
| Android, most phones (2017 and newer) | `AirDropX-android-arm64.apk` | Smallest download; pick this one first |
| Android, older 32-bit phones | `AirDropX-android-armv7.apk` | |
| Android, any phone | `AirDropX-android-universal.apk` | Larger; works everywhere |

Android 7.0 or newer. Allow "install unknown apps" for your browser or file manager.

### "App not installed" / "package appears to be invalid"

That message almost always means the download was cut off or damaged: the file can have the right size and
still be broken. Delete it and download again, ideally on Wi-Fi with the screen on. You can check a download
against `SHA256SUMS.txt` on the release page. If you installed a different build of AirDropX before, uninstall
it first.

## What it does

- **Air Grab.** Close your hand in front of the camera to pick up a file, photos, your clipboard or your
  screen. Trusted devices nearby know it is coming. Open your hand at one of them and it lands there.
- **Fast transfers both ways.** PC ↔ phone, phone ↔ phone, PC ↔ PC, no internet needed. Folders, many files,
  many devices at once, hotspot mode, resumes after Wi-Fi drops.
- **Phone transfer.** Apps, photos, videos, music, documents, contacts, WhatsApp status, clone a phone.
- **Device link.** Clipboard send and sync, notes and links, find my device, phone as touchpad and keyboard,
  media keys, presentation remote, battery status.
- **Organizations.** One admin signs a policy for a whole team: trusted members, blocked file types, size limits,
  feature switches and a tamper-evident activity log.
- **Private by design.** Everything stays on your network. TLS with pinned certificates, 6-digit pairing codes,
  programs are never opened or auto-accepted.

## First run

1. Put both devices on the same Wi-Fi (or use hotspot mode).
2. Pair them once: Devices → choose the other device → compare the 6-digit code.
3. Windows asks to allow AirDropX through the firewall the first time: allow it on **private** networks.

## Notes

- On Windows, hand detection uses a lightweight shape detector and is in beta: it works best in good light
  against a plain background. Android uses an on-device hand-landmark model; camera frames never leave the device.
- This repository hosts the app downloads only.
