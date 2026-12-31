# Downloads

Free software by Nikola Damnjanovic.

| Program | What it does | Version | Download |
|---|---|---|---|
| [Termnik](#termnik) | SSH / SFTP / FTP / FTPS / RDP client in a single exe file | 0.7.0 | [Termnik.exe](https://github.com/Techa13/downloads/releases/download/termnik-v0.7.0/Termnik.exe) |
| [py-mon](#py-mon) | Monitoring server for Linux and Windows machines, with a web dashboard and alerts | 2.8.0 | [deb](https://github.com/Techa13/downloads/releases/download/py-mon-v2.8.0/py-mon_2.8.0_all.deb), [tar.gz](https://github.com/Techa13/downloads/releases/download/py-mon-v2.8.0/py-mon-2.8.0-linux.tar.gz) |

All versions are on the [Releases](https://github.com/Techa13/downloads/releases) page. The "Source code" archives there are added by GitHub and contain only this page and the license files, not the programs.

## Termnik

A lightweight, portable SSH / SFTP / FTP / FTPS / RDP client for Windows.

- Terminal tabs, and typing into several terminals at once (MultiExec)
- SFTP, FTP and FTPS file transfers
- SSH tunnels: local, remote and dynamic (SOCKS proxy)
- Jump hosts
- Import of sessions from MobaXterm
- Saved passwords and keys are encrypted with your master password (AES-256-GCM, Argon2id)

**Requirements:** Windows 10 or 11, 64-bit, with the [Microsoft Edge WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/). Most Windows 10 and 11 computers already have it.

**Getting started:** there is no installer. Download `Termnik.exe`, put it in its own folder and run it. Your data is saved in `termnik.json` next to the exe, or in `%APPDATA%\Termnik` if that folder is not writable. Session names, addresses, users and tunnels in that file are not encrypted, so do not share it.

**Updating:** close Termnik and replace `Termnik.exe` with the new one. Keep `termnik.json`.

**Windows warning:** the exe is not digitally signed, so SmartScreen may show "Windows protected your PC". Check the file first, then choose **More info** and **Run anyway**. To check it, run this in PowerShell and compare the result with the SHA256 in the release notes:

```powershell
Get-FileHash .\Termnik.exe
```

**License:** free for personal and business use, see [LICENSE.txt](termnik/LICENSE.txt). Termnik includes open source components, see [THIRD-PARTY-LICENSES.txt](termnik/THIRD-PARTY-LICENSES.txt).

## py-mon

A monitoring server for Linux, with a web dashboard, history and alerts. Agents on Linux and Windows machines send it system, process, service, Docker and database metrics. Both agents are included in the server packages.

**Requirements:** Linux with systemd and Python 3.10 or newer.

**Debian / Ubuntu:** download the `.deb` and run:

```bash
sudo apt install ./py-mon_2.8.0_all.deb
```

**Other distributions:** download the `.tar.gz` and run:

```bash
tar xzf py-mon-2.8.0-linux.tar.gz
cd py-mon-2.8.0
sudo ./install.sh
```

The dashboard is on port 8000. The full manual is `README.md` in the archive, or `/usr/share/doc/py-mon/README.md` after installation. SHA256 sums are in the [release notes](https://github.com/Techa13/downloads/releases/tag/py-mon-v2.8.0).

**License:** free for personal and business use, see [LICENSE.txt](py-mon/LICENSE.txt). py-mon includes open source components, see [THIRD-PARTY-LICENSES.txt](py-mon/THIRD-PARTY-LICENSES.txt).

## Problems and suggestions

Open an [issue](https://github.com/Techa13/downloads/issues) and include the program name and version. Issues are public: do not post passwords, keys, server addresses or your `termnik.json`.
