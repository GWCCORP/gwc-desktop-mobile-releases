# GWC desktop + mobile releases

Binary release targets for the download page on gwc-corp.com. **Source lives in
`GWCCORP/gwc`** — this repository holds artifacts only.

It exists because `gwc/web/src/lib/download-data.ts` builds every download URL as

```
https://github.com/GWCCORP/gwc-desktop-mobile-releases/releases/download/gwc-v{VERSION}/{FILE}
```

and until 2026-08-20 that repository did not exist, so every link on the
download page pointed at a 404. Each platform entry was correspondingly marked
`available: false`.

## What goes here

| File | Platform | Notes |
|---|---|---|
| `GWC-Mobile.apk` | Android | Release-signed, sideload-installable. This is the user download. |
| `GWC-Mobile.aab` | Android | **Not a user download.** Play upload format; kept as the provenance record of what was submitted. |
| `GWC-Studio-win64.zip` | Windows | Portable build, no installer. |
| `GWC-Studio-mac-arm64.tar.gz` | macOS | |
| `GWC-Studio-linux-x64.tar.gz` | Linux | |
| `GWC-Mobile.ipa` | iOS | Only for MDM/Configurator installs; the App Store listing supersedes it. |

## Rules

- **Never publish a file the download page is not ready to link, and never mark a
  platform `available: true` before its artifact is actually uploaded here.** A
  download page linking to a 404 is worse than one honestly marked unavailable.
- Every artifact must have its real `sha256` recorded in `gwc/shared/releases.json`.
  Empty hashes were the prior state and mean the download cannot be verified.
- Desktop/Studio versions (`1.0.x`) and the mobile app version (`1.0.0+NN`) are
  **different version lines for different products**. Do not unify them.
