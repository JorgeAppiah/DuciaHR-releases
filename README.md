# Ducia HR Desktop — Public Releases

This repository hosts the public binary releases for the Ducia HR desktop app.

The app source lives in the private repository [JorgeAppiah/DuciaHR](https://github.com/JorgeAppiah/DuciaHR).

## Latest release

See the [releases page](https://github.com/JorgeAppiah/DuciaHR-releases/releases/latest) or download directly:

- **Apple Silicon (M1/M2/M3/M4)**: [Ducia.HR-mac-arm64.dmg](https://github.com/JorgeAppiah/DuciaHR-releases/releases/latest/download/Ducia.HR-mac-arm64.dmg)
- **Intel Mac**: [Ducia.HR-mac-x64.dmg](https://github.com/JorgeAppiah/DuciaHR-releases/releases/latest/download/Ducia.HR-mac-x64.dmg)

The official download page with OS detection is at [duciahr.com/download](https://duciahr.com/download/).

## Code signing & notarization

All `.dmg` files are signed with **Developer ID Application: Solar Taxi Limited (2ZUBK65442)** and notarized by Apple's notary service. To verify locally:

```bash
codesign -dvv "Ducia HR.app"
xcrun stapler validate "Ducia.HR-mac-arm64.dmg"
spctl -a -vv "Ducia HR.app"
```

## License

Closed-source binary distribution. © 2026 Ducia HR.
