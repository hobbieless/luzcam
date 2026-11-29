# LuzCam 0.12.5-preview para macOS

Estado revisado el 29 de noviembre de 2026. Este documento describe los paquetes de macOS publicados en GitHub y el alcance de las comprobaciones realizadas.

## Paquetes

Las dos variantes son para equipos **Apple Silicon (ARM64)** y contienen la misma versión de LuzCam:

| Paquete | Sistema mínimo declarado | Runtime Qt | Archivos |
| --- | --- | --- | --- |
| Compatibilidad amplia | macOS 12 Monterey | Qt 6.8.3 | DMG instalable y ZIP portable |
| Compatibilidad reciente | macOS 13 Ventura | Qt 6.11.3 | DMG instalable y ZIP portable |

Descarga los archivos desde la [publicación 0.12.5-preview](https://github.com/hobbieless/luzcam/releases/tag/macos-apple-silicon-0.12.5-preview). Allí también están las [notas de instalación](https://github.com/hobbieless/luzcam/releases/download/macos-apple-silicon-0.12.5-preview/RELEASE-NOTES-MAC.md) y las sumas del fichero [SHA256-Mac.txt](https://github.com/hobbieless/luzcam/releases/download/macos-apple-silicon-0.12.5-preview/SHA256-Mac.txt).

## Instalación

- **DMG:** abre la imagen y arrastra LuzCam a Aplicaciones.
- **ZIP portable:** descomprímelo y abre LuzCam desde la carpeta extraída; conserva juntos los contenidos de esa carpeta.
- La primera apertura puede mostrar el aviso habitual de macOS para una app descargada. Estas compilaciones tienen firma ad hoc para detectar cambios, pero no firma Developer ID ni notarización. Si Gatekeeper bloquea el primer inicio, sigue el flujo de autorización de macOS en Ajustes del Sistema después de verificar que descargaste el paquete desde la publicación oficial.
- Comprueba el SHA-256 del archivo descargado con el manifiesto adjunto a esa misma publicación.

No se incluye una compilación Intel (x86_64). No se requiere instalar Python o Qt por separado para usar estos paquetes.

## Comprobación documentada

- El responsable abrió y probó manualmente la aplicación en macOS Ventura dentro de UTM; el arranque y el uso básico quedaron confirmados.
- El ensayo confirma ese entorno y esa sesión. No equivale a una matriz exhaustiva de pruebas sobre cada versión de macOS ni sobre todos los modelos de Mac.
- La variante macOS 12 está construida con un runtime compatible con macOS 12, pero no consta una prueba de arranque en un Mac físico con Monterey.
- La publicación continúa marcada como **pre-release**. Las dos variantes se ofrecen como previews.

## Alcance y límites

La aplicación es un recurso educativo. Las mediciones ópticas, el ruido, la profundidad de campo y algunos efectos de exposición son aproximaciones para explicar los controles fotográficos; no constituyen una simulación física calibrada.

La firma ad hoc no ofrece la experiencia de instalación sin avisos de una aplicación Developer ID notarizada. Esta publicación no requiere ni afirma notarización.

## Mac release notes (English)

The 0.12.5 preview includes two Apple Silicon (ARM64) builds: macOS 12+ with Qt 6.8.3 and macOS 13+ with Qt 6.11.3. Each is available as a DMG installer and a portable ZIP on the [GitHub release page](https://github.com/hobbieless/luzcam/releases/tag/macos-apple-silicon-0.12.5-preview).

The owner confirmed a manual launch and basic use in a macOS Ventura UTM virtual machine. This is not a full compatibility test across all supported macOS releases or Mac models. The macOS 12 build target has not been separately confirmed on a physical Monterey Mac.

Packages are ARM64 only, ad hoc signed, and not Developer ID signed or notarized. macOS may ask for approval on first launch. Verify the downloaded package against the SHA-256 manifest included with the release. The release remains a pre-release.
