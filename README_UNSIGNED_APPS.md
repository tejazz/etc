# Running Unsigned Desktop Builds

This repository publishes unsigned desktop artifacts for macOS, Windows, and Linux via GitHub Releases.
Unsigned apps are intended for internal or testing use.

## Download artifacts

1. Open the repository's **Releases** page.
2. Open the latest release and download the artifact for your OS.
   - macOS: `.dmg` or `.zip`
   - Windows: `.exe` (NSIS installer)
   - Linux: `.AppImage` or `.deb`

## macOS

macOS will warn because the app is unsigned.

1. Try opening the app normally once.
2. In Finder, right-click the app and choose **Open**.
3. Click **Open** in the warning dialog.

If it is still blocked, remove quarantine flags:

```bash
xattr -dr com.apple.quarantine "/Applications/Etcetra.app"
```

If you run from the extracted ZIP instead of Applications, use that path in the command.

## Windows

Windows SmartScreen may show "Windows protected your PC".

1. Click **More info**.
2. Click **Run anyway**.

Only do this for builds from your trusted repository release page.

## Linux

### AppImage

```bash
chmod +x Etcetra-<version>-<arch>.AppImage
./Etcetra-<version>-<arch>.AppImage
```

### Debian package

```bash
sudo apt install ./Etcetra-<version>-<arch>.deb
```

## Troubleshooting

- Re-download if the file was partially downloaded.
- Verify checksum or tag if your team publishes checksums.
- Make sure you are using the correct architecture artifact (`x64` vs `arm64`).
- On macOS, move the app to `/Applications` before first launch for fewer permission prompts.
