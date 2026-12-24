<p align="center">
  <img src="docs/images/banner-en.jpg" alt="Kunimi: a free CCTV viewer for Windows with live view and playback" width="100%">
</p>

https://github.com/user-attachments/assets/b8eaefc7-2739-4554-aa28-36693103aba8

<p align="center">On-screen text is in Chinese. <a href="https://www.youtube.com/watch?v=mh-WUSG9kgw">Watch in 1080p with English subtitles on YouTube</a>.</p>

[![Latest release](https://img.shields.io/github/v/release/kizaki-R/Kunimi?label=release&color=7f63e0)](https://github.com/kizaki-R/Kunimi/releases/latest)
[![Windows 10 / 11](https://img.shields.io/badge/Windows-10%20%2F%2011-5531b4)](#download)
[![Freeware](https://img.shields.io/badge/license-freeware-e0425f)](LICENSE)

# Kunimi: a free CCTV viewer for Windows

[繁體中文](README.md) · **English**

Kunimi is a free desktop CCTV viewer for Windows. It connects to a security camera recorder (NVR or DVR) by serial number or IP address, so you can watch live video, play back recordings, take snapshots and save clips. **No Internet Explorer and no browser plug-in needed.**

**[Download the latest version](https://github.com/kizaki-R/Kunimi/releases/latest)** · [Features](#features) · [Compatibility](#compatibility) · [FAQ](#faq) · [Disclaimer](#disclaimer)

> [!IMPORTANT]
> Kunimi has been fully tested with one recorder only, connected by serial number. Other brands, models and firmware may not work. The interface is in Traditional Chinese only. See [Compatibility](#compatibility) before you download.

## Screenshots

![Live view: nine cameras at once with the channel list on the right](docs/images/live.png)

![Playback: four cameras in sync with a 24-hour timeline below](docs/images/replay.png)

This is the real interface. The camera pictures are replaced with illustrations.

## Features

**Live view**

- 1, 2, 4, 9, 12 or 16 cameras at once
- Several recorders together, with automatic reconnect
- Click a channel to switch, double-click to enlarge, scroll to zoom in

**Playback**

- Play recordings on the recorder by date, up to 4 cameras in sync
- Jump to any time on a 24-hour timeline
- Mark a start and an end, and save that part as MP4

**Snapshots, recording and video files**

- Take snapshots or record live video to MP4, split every 15 minutes
- Open video files on your PC with speed control, reverse and frame-by-frame viewing

## Download

1. Get the file starting with `Kunimi-Setup` from the [latest release](https://github.com/kizaki-R/Kunimi/releases/latest).
2. Run it and follow the steps. It installs for your account only and does not need administrator rights.
3. On first start, a guide helps you add your recorder. Have its serial number or address ready, plus the user name and password.

You need 64-bit Windows 10 or 11.

The installer is not digitally signed, so Windows may say "Windows protected your PC". Check that you downloaded it from this page, then choose "More info" and "Run anyway".

## Compatibility

| Item | Status |
|---|---|
| Recorder | Fully tested with one recorder by serial number; others may not work |
| Connection | Serial number (P2P) or IP address |
| ONVIF, RTSP | Not supported. Kunimi cannot connect to a single camera directly |
| Video | H.264 and H.265 |
| Interface | Traditional Chinese |

Whether your recorder works or not, please tell us the brand and model in [Issues](https://github.com/kizaki-R/Kunimi/issues).

## FAQ

### How do I watch my security cameras on a PC?

Install Kunimi, enter the serial number or IP address of the recorder in the guide, and sign in with the recorder's user name and password. The recorder has to be [compatible](#compatibility).

### Do I need Internet Explorer or ActiveX?

No. Kunimi is a standalone Windows program and does not use a browser.

### Can I watch from another place?

Yes, by serial number, without opening ports on your router. The connection involves the manufacturer's servers; see [Privacy and security](#privacy-and-security).

### The picture is black, or Windows says H.265 is missing

If the recorder sends H.265, Windows needs the HEVC Video Extensions from the Microsoft Store, which may cost money. The installer checks for it and tells you.

## Privacy and security

- When you connect by serial number, the serial number and your network address are sent to the manufacturer's servers to find the recorder. If a direct connection is not possible, those servers relay the sign-in and the video.
- The recorder decides how the connection is encrypted. Some old firmware sends passwords in plain text, so use a separate password, and use a VPN on networks you do not trust.
- Passwords you choose to remember are kept in Windows Credential Manager.
- Snapshots and recordings are not encrypted.
- Kunimi has no telemetry.

## Disclaimer

- **Connect only to equipment that you own or are authorised to manage.** Watching or recording people without permission may be illegal, and the user is responsible for it.
- Camera pictures may contain other people's personal data. Follow your local laws on notice, storage, use and deletion.
- Kunimi is unofficial and independent. It is not affiliated with, licensed or endorsed by any recorder or camera manufacturer. Trademarks belong to their owners.
- It may stop connecting after a firmware update or a change to the manufacturer's servers. Check the terms of your equipment and of the manufacturer's services before you use it.
- Do not rely on Kunimi as your only security or recording system. Video and recordings can stop when the connection drops, the program fails or the disk is full. Back up the original files from the recorder for anything important.
- The software is provided "as is", without warranty of any kind. To the extent permitted by law, the author is not liable for damage arising from its use. The full terms are in [LICENSE](LICENSE).

## Reporting problems

Use [Issues](https://github.com/kizaki-R/Kunimi/issues). **Do not post the IP address, serial number, user name, password or pictures from your cameras.** Report security problems privately as described in [SECURITY.md](SECURITY.md).

## License

Kunimi is freeware, not open source. People and companies may use it for free and share the unmodified installer. You may not sell it, or change it and pass it on. See [LICENSE](LICENSE), and [NOTICE](NOTICE) for third-party components.
