# LuzCam

**Un laboratorio visual para entender cómo se hace una fotografía.** Ajusta apertura, velocidad y sensibilidad; sigue la luz por la cámara y observa cómo cambia la imagen.

LuzCam es un proyecto educativo gratuito de Hobbieless, creado por César González. Ofrece un simulador para navegador y una aplicación de escritorio con la misma experiencia para Windows y macOS.

## Probar y descargar

- **Aplicación web:** [abrir LuzCam](https://hobbieless.com/luzcam/app/)
- **Windows:** [Microsoft Store](https://apps.microsoft.com/detail/9NWDHHBSV5K9)
- **macOS (preview, Apple Silicon):** [página de descarga](https://github.com/hobbieless/luzcam/releases/tag/macos-apple-silicon-0.12.5-preview)
  - macOS 12 o posterior: [DMG](https://github.com/hobbieless/luzcam/releases/download/macos-apple-silicon-0.12.5-preview/LuzCam-0.12.5-preview-macOS12plus-arm64.dmg) · [ZIP portable](https://github.com/hobbieless/luzcam/releases/download/macos-apple-silicon-0.12.5-preview/LuzCam-0.12.5-preview-macOS12plus-arm64.zip)
  - macOS 13 o posterior: [DMG](https://github.com/hobbieless/luzcam/releases/download/macos-apple-silicon-0.12.5-preview/LuzCam-0.12.5-preview-macOS13plus-arm64.dmg) · [ZIP portable](https://github.com/hobbieless/luzcam/releases/download/macos-apple-silicon-0.12.5-preview/LuzCam-0.12.5-preview-macOS13plus-arm64.zip)
  - [Detalles de compatibilidad y pruebas de macOS](docs/MACOS.md)
  - [Notas de instalación](https://github.com/hobbieless/luzcam/releases/download/macos-apple-silicon-0.12.5-preview/RELEASE-NOTES-MAC.md) · [sumas SHA-256](https://github.com/hobbieless/luzcam/releases/download/macos-apple-silicon-0.12.5-preview/SHA256-Mac.txt)
- **Información del proyecto:** [hobbieless.com/luzcam](https://hobbieless.com/luzcam/)

Los paquetes de macOS son para Apple Silicon (ARM64), están firmados localmente y no están notarizados. La primera apertura puede requerir confirmación de macOS.

La simulación es didáctica: las mediciones ópticas y algunos efectos de imagen son aproximaciones.

## Ejecutar desde el código

Consulta [cómo ejecutar y compilar LuzCam](docs/BUILDING.md). Para información sobre tratamiento de datos y componentes de terceros, consulta [privacidad](docs/PRIVACY.md) y [avisos de terceros](docs/THIRD-PARTY-NOTICES.md).

## Licencia y créditos

El código original se distribuye bajo **GNU GPL v3.0**. Las imágenes, tipografías y dependencias mantienen sus licencias y créditos propios; consulta [LICENSE](LICENSE), [COPYRIGHT](COPYRIGHT.md) y [CREDITS](CREDITS.md).

CameraSim y Canon Outside of Auto se consultaron únicamente como inspiración didáctica. LuzCam tiene una implementación, interfaz, textos y recursos propios; es un proyecto independiente y no está afiliado ni respaldado por esos referentes.

La documentación de macOS detalla compatibilidad, instalación y pruebas de esta preview.

## English

**A visual lab for learning how a photograph is made.** Adjust aperture, shutter speed and sensitivity, follow light through the camera, and see how the image changes.

LuzCam is a free educational project by Hobbieless, created by César González. It offers a browser simulator and a desktop application with the same experience for Windows and macOS.

- **Web app:** [open LuzCam](https://hobbieless.com/luzcam/app/)
- **Windows:** [Microsoft Store](https://apps.microsoft.com/detail/9NWDHHBSV5K9)
- **macOS (preview, Apple Silicon):** [download page](https://github.com/hobbieless/luzcam/releases/tag/macos-apple-silicon-0.12.5-preview)
  - macOS 12 or later: [DMG](https://github.com/hobbieless/luzcam/releases/download/macos-apple-silicon-0.12.5-preview/LuzCam-0.12.5-preview-macOS12plus-arm64.dmg) · [portable ZIP](https://github.com/hobbieless/luzcam/releases/download/macos-apple-silicon-0.12.5-preview/LuzCam-0.12.5-preview-macOS12plus-arm64.zip)
  - macOS 13 or later: [DMG](https://github.com/hobbieless/luzcam/releases/download/macos-apple-silicon-0.12.5-preview/LuzCam-0.12.5-preview-macOS13plus-arm64.dmg) · [portable ZIP](https://github.com/hobbieless/luzcam/releases/download/macos-apple-silicon-0.12.5-preview/LuzCam-0.12.5-preview-macOS13plus-arm64.zip)
  - [Installation notes](https://github.com/hobbieless/luzcam/releases/download/macos-apple-silicon-0.12.5-preview/RELEASE-NOTES-MAC.md) · [SHA-256 checksums](https://github.com/hobbieless/luzcam/releases/download/macos-apple-silicon-0.12.5-preview/SHA256-Mac.txt)
- **Project information:** [hobbieless.com/luzcam](https://hobbieless.com/luzcam/)

The macOS packages are for Apple Silicon (ARM64), locally signed and not notarized. macOS may ask you to confirm the first launch.

The simulation is educational; optical measurements and some image effects are approximations. The original code is licensed under **GNU GPL v3.0**. Artwork, fonts and dependencies retain their own terms and credits. CameraSim and Canon Outside of Auto were consulted only as educational inspiration; LuzCam is independently implemented and is not affiliated with or endorsed by them.
