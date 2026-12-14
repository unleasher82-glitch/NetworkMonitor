# Network Monitor

A desktop app for Windows and macOS that shows what your computer is talking to on the network, and why an app can't connect.

By Mohammad Ali.

## Download

### Windows

Get **NetworkMonitor-1.0.4-x64.msi** from the [Releases](../../releases) page and run it. It replaces any earlier 1.0.x and keeps your settings.

- Windows 10 or 11, 64-bit.
- Live capture needs the free [Npcap](https://npcap.com) driver. The installer offers to download it; saved `.pcap` / `.pcapng` files open without it.
- The installer is not code-signed yet, so Windows SmartScreen may warn before it runs.

SHA-256 of `NetworkMonitor-1.0.4-x64.msi`:

```
B6366F8638E966EAD44C47CA6C8E52225A96BF7CD474CA89B57B171463673D34
```

### macOS

Get the installer for your Mac from the **Network Monitor 1.0.4 for macOS** release on the [Releases](../../releases) page:

- **NetworkMonitor-1.0.4-macOS-AppleSilicon.pkg** for Macs with an M1 chip or later
- **NetworkMonitor-1.0.4-macOS-Intel.pkg** for Intel Macs

Notes:

- macOS 13 Ventura or later. The app is installed in Applications.
- The installer isn't notarised by Apple yet, so macOS blocks it the first time. After that first attempt, open System Settings → Privacy & Security, scroll down, click **Open Anyway** next to the message about the .pkg, and confirm with your password or Touch ID. (On macOS 13 and 14, Control-click the .pkg and choosing **Open** also works.)
- On first start, allow **Network Monitor** in System Settings → General → Login Items. Its small helper lets the app capture without an administrator password and name the program behind each connection; Settings → General can remove it again. Saved `.pcap` / `.pcapng` files open without it.
- This is the first macOS build. It was tested on an Apple Silicon Mac; the Intel build hasn't been tried on an Intel Mac yet.

SHA-256:

```
C6D59E9490431700C2A3F0665249D33C48C99C4023BEE0EB8DFE0A75FB5FEA95  NetworkMonitor-1.0.4-macOS-AppleSilicon.pkg
84F3EB4787C6CEA8993B9B71566686A1F2B47B1F83E4DF271A6EDAB0710B62D4  NetworkMonitor-1.0.4-macOS-Intel.pkg
```

## What it does

- **Overview:** live traffic chart, totals, and the busiest hosts (with country flag and network owner), services and programs.
- **Inspect:** every connection, with filters for address, port, country, service, program and direction, and a switch to show or hide Windows services.
- **App connectivity:** follows each connection through name lookup, Windows Firewall, connect, proxy and HTTPS, shows where it stops and what to do about it, and copies a report for IT.
- **Notifications:** data thresholds, favourite hosts, an IP blacklist, app connection failures, optional webhook. Each type can pop up or just be recorded.
- Pause and resume, thumbnail mode, English and Arabic (right-to-left), 13 themes.

All analysis happens on your computer. There is no telemetry and no account.

**On macOS** the screens, languages and themes are the same. The differences: a **Show system services** switch hides macOS's own background programs; the firewall step shows the macOS firewall's setting (it doesn't log each block); a menu-bar icon takes the place of the tray icon; notifications go to Notification Center; and shortcuts use ⌘.

## What's new in 1.0.4

### New feature: Show Windows services

Inspect and App connectivity have a new **Show Windows services** switch. Turn it off to hide svchost.exe and the other Windows system programs, so the lists show only your own apps. The switch says how many entries it is hiding, it works the same on both pages, and your choice is remembered. Totals, the chart and notifications still count everything.

![Show Windows services switch on the Inspect page](docs/screenshots/show-windows-services.png)

### Fixed

| Problem | Fixed in 1.0.4 |
|---|---|
| Network Monitor listed itself in App connectivity as an app with failing name lookups. | It now looks up host names in a way that doesn't create those failures, and it leaves its own lookups out of the list. |
| On the start page, with export turned on, the Browse… button could sit behind the file name box. | The folder box, Browse… and the file name now fit side by side at every window size. |

### Security hardening

A security review found no confirmed vulnerability, but ten places that could be made safer. All ten are addressed in 1.0.4. Most of them concern **Restart as administrator**: they stop another program running on your PC from using the administrator window to change protected files.

- **Settings and exports as administrator:** they are never written through redirected (linked) folders.
- **Npcap download:** the installer runs from a folder that other programs can't add files to, and it must be the version npcap.com offers, not an older one.
- **Install folder:** if you install somewhere other than Program Files, the folder now gets the same protection as Program Files.
- **Administrator window:** it ignores developer and browser settings that a normal program could change.
- **Report for IT:** names received from the network can no longer add fake lines to the report.
- **Capture files:** a specially made capture file can no longer make memory use grow without limit.

## Screenshots

Network Monitor running on sample traffic.

**Overview:** traffic chart, totals, top hosts, services and programs.

![Overview](docs/screenshots/overview.png)

**Start page:** pick an adapter (busiest first) or open a capture file, with filters and optional export.

![Start page](docs/screenshots/start-page.png)

**Top hosts, services and programs:** country flags and network owners, "Unrecognised ports", programs grouped by file.

![Top hosts, services and programs](docs/screenshots/overview-top-lists.png)

**Inspect:** every connection, with filters and sorting.

![Inspect](docs/screenshots/inspect.png)

**App connectivity:** where each connection stops on its way out: name lookup, firewall, connect, proxy, HTTPS.

![App connectivity](docs/screenshots/app-connectivity.png)

**Destination details:** what failed, the likely cause, what to do, and each step of the last attempt.

![Destination details](docs/screenshots/app-connectivity-details.png)

**Settings → Appearance:** 13 themes, custom palette and interface scale.

![Settings, Appearance](docs/screenshots/settings-appearance.png)

**Live Terminal theme**

![Live Terminal theme](docs/screenshots/theme-live-terminal.png)

**Home Helper theme**

![Home Helper theme](docs/screenshots/theme-home-helper.png)

**Ops Glass theme**

![Ops Glass theme](docs/screenshots/ops-glass-theme.png)

**Arabic:** the interface in Arabic, laid out right to left.

![Arabic interface](docs/screenshots/arabic.png)

## Licence

All rights reserved. This is proprietary software; see [LICENSE](LICENSE). No permission is granted to copy, modify, redistribute, or reverse-engineer it.

## Third-party components

See [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt). Location data: IP Geolocation by [DB-IP](https://db-ip.com), licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
