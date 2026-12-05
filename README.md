# DevRelay releases

Windows installers for DevRelay. The source code is kept elsewhere; this repository only holds release files.

## Install

1. Open the [latest release](https://github.com/JoKeRxTD/DevRelay-releases/releases/latest).
2. Download `DevRelay-Setup-<version>-x64.exe` and run it.
3. The installer is not code-signed, so Windows SmartScreen may warn you. Choose **More info → Run anyway** if you trust the source.

## Updates

DevRelay 1.6.0 and later check this repository for new versions, download them in the background, and offer to restart. You can turn automatic updates off in **Application settings → Updates**.

Each release also includes a `.sha256` file if you want to check the installer by hand:

```powershell
Get-FileHash .\DevRelay-Setup-1.6.0-x64.exe -Algorithm SHA256
```
