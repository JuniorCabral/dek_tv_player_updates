# Dek TV Player — canal publico de updates

O app consulta este repositorio **direto no GitHub** (sem auth), via:

`https://raw.githubusercontent.com/JuniorCabral/dek_tv_player_updates/master/manifests/<arquivo>.json`

## Plataformas / flavors

| Arquivo | Variante | Asset |
|---------|----------|-------|
| `manifests/android-firetv.json` | Fire TV / TV box | `dektv-player-firetv.apk` |
| `manifests/googletv.json` | Google TV | `dektv-player-googletv.apk` |
| `manifests/android-mobile.json` | Android mobile | `dektv-player-mobile.apk` |
| `manifests/ios.json` | iOS mobile | TestFlight / App Store |
| `manifests/windows.json` | Windows desktop | `dektv-player-windows.exe` |
| `manifests/linux.json` | Linux desktop (amd64) | `dektv-player-linux-amd64.deb` |
| `manifests/macos.json` | macOS (reservado) | — |

## Publicar versao

1. Build release com o flavor correto (`firetv` / `googletv` / `mobile` / `firetvlegado`).
2. Windows: `scripts/package-windows-exe.ps1` → `dist/dektv-player-windows.exe`.
3. Linux: build na VPS (`dek_tv/scripts/build-linux-player-on-vps.ps1`) + `package-linux-deb.sh` → `dektv-player-linux-amd64.deb`.
4. GitHub Release (tag `vX.Y.Z`) com **todos** os assets (Android + Windows + Linux) na mesma tag.
5. Atualize o JSON de **cada** variante (`version_name`, `version_code`, `download_url`) — inclusive `linux.json`.
6. Commit + push.

`version_code` deve ser inteiro crescente (bate com `+N` do `pubspec.yaml`). Não deixe Linux/Windows atrás do Android.

### Builds Flutter (app_player)

```bash
flutter build apk --release --flavor firetv --dart-define=DEK_VARIANT=firetv
flutter build apk --release --flavor googletv --dart-define=DEK_VARIANT=googletv
flutter build apk --release --flavor mobile --dart-define=DEK_VARIANT=mobile
flutter build windows --release
# Linux (na VPS): .\scripts\build-linux-player-on-vps.ps1
# VERSION=1.0.X ./scripts/package-linux-deb.sh dist/dektv-player-linux-x64.tar.gz dist/dektv-player-linux-amd64.deb
```

iOS (macOS + Xcode):

```bash
flutter build ipa --dart-define=DEK_VARIANT=mobile
```
