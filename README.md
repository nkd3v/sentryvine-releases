# SentryVine for Windows

Release builds of [SentryVine](https://oci1.tail934945.ts.net). SentryVine keeps other programs on your PC away
from your saved passwords, cookies and app sign-ins. This repository holds only the builds; the source is
not published.

## Install

1. Download `SentryVine-win-x64.zip` from the [latest release](https://github.com/nkd3v/sentryvine-releases/releases/latest).
2. Unzip it and run **Install SentryVine**. Windows asks for administrator rights.

Needs Windows 10 or 11 (64-bit) and the .NET 9 runtime (`winget install Microsoft.DotNet.Runtime.9`).
The installer adds the [Dokany](https://dokan-dev.github.io) file system if it is missing.

To upgrade, install the new release over the old one. To remove SentryVine, run `scripts\uninstall.ps1`
from an elevated PowerShell in the unzipped folder.
