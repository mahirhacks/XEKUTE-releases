# XEKUTE downloads

Installers and changelogs for [XEKUTE](https://mahirhacks.pages.dev/xekute/), a
local-first workspace for authorized penetration testing and vulnerability
assessment on Windows.

This repository holds downloads only. It does not contain the source code.

## Install

1. Download `XEKUTESetup.exe` from the
   [latest release](https://github.com/mahirhacks/XEKUTE-releases/releases/latest).
2. Run it. The installer is not code-signed, so Windows may show an "Unknown
   publisher" warning.

To check the download, compare its SHA-256 with `SHA256SUMS.txt` on the same
release page:

```powershell
Get-FileHash .\XEKUTESetup.exe -Algorithm SHA256
```

## Update

XEKUTE 0.6.6 and newer find updates by themselves. Version 0.6.5 and older need
0.6.6 installed by hand once. Your settings and projects are kept.

## What changed

See the [changelog](CHANGELOG.md) for every version.

Use XEKUTE only on systems you own or have written permission to test.
