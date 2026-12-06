<div align="center">

<img src="https://github.com/theowlstack.png?size=160" width="96" alt="TheOwlStack logo" />

# Owlsight

**A lightweight system monitor, cleaner and optimizer for Windows 10 and 11.**

See what your PC is doing right now, find out why it's slow, and clear junk safely, without sending anything off your PC.

[![Download](https://img.shields.io/github/v/release/theowlstack/owlsight-releases?label=Download&style=for-the-badge&color=9be22d&labelColor=0b1220)](https://github.com/theowlstack/owlsight-releases/releases/latest)
&nbsp;
![Windows 10 and 11](https://img.shields.io/badge/Windows-10%20%7C%2011-0b1220?style=for-the-badge&logo=windows&logoColor=white)
&nbsp;
![Free](https://img.shields.io/badge/Price-Free-0b1220?style=for-the-badge)

</div>

![Owlsight overview](docs/overview.png)

## What it does

- **Overview:** live CPU, memory, GPU, network and drives, with a one-click **Why is it slow?** check that names the apps responsible and takes you to where you can fix it.
- **Performance, Network, Storage:** per-core load, clocks, temperatures, network speed test, disk usage and drive health.
- **Cleanup:** shows every file before anything is removed. Only safe categories are ever selected for you.
- **Processes:** apps, background and Windows processes, plus startup apps with a Task Manager-style **startup impact** rating.
- **Health:** a score with suggestions, and a local history of busy moments so you can spot patterns.
- **Floating widget:** an always-on-top readout in three styles (Default, Heat, Ribbon), vertical or one line, with lock and open buttons.

![Owlsight performance](docs/performance.png)

## Download and install

1. Open the [latest release](https://github.com/theowlstack/owlsight-releases/releases/latest) and download `Owlsight-Setup-<version>.exe`.
2. Run it. It installs for your user account only, so it doesn't need admin rights.
3. Start Owlsight from the Start menu.

**Windows SmartScreen:** Owlsight isn't code-signed yet, so Windows may show "Windows protected your PC". Click **More info**, then **Run anyway**. To check that your download is the original, compare its SHA-256 with the one in the release notes:

```powershell
Get-FileHash .\Owlsight-Setup-0.1.0.exe -Algorithm SHA256
```

**Requirements:** Windows 10 version 1809 or later, or Windows 11 (64-bit). Nothing else to install; the runtime is included.

**Uninstall:** Settings → Apps → Installed apps → Owlsight → Uninstall. It closes Owlsight and removes the program, its shortcuts and its start-at-sign-in entry, then asks whether to delete your settings and history too (they're in `%LOCALAPPDATA%\Owlsight`).

**Antivirus warning or "Unable to execute file in the temporary directory"?** New, unsigned installers can be blocked by some antivirus products (for example Avast's or AVG's reputation checks) before they build up a track record. The download here is the original if its SHA-256 matches the release notes. A Microsoft Store version, signed by Microsoft, is on the way.

## Privacy

Everything Owlsight measures stays on your PC. The only feature that goes online is the network speed test, and only when you start it. There are no accounts, ads or tracking.

## Feedback

Found a bug or have an idea? [Open an issue](https://github.com/theowlstack/owlsight-releases/issues).

## Licence

Owlsight is free to download and use under the [Owlsight End-User Licence](LICENSE). It is proprietary software: the source code is not published, and this repository contains only release builds and documentation.

<div align="center">

© 2026 TheOwlStack. All rights reserved. · [github.com/theowlstack](https://github.com/theowlstack) · [YouTube](https://www.youtube.com/@theowlstack)

</div>
