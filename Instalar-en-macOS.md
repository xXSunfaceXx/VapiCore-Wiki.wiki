# Instalar VapiCore en macOS

[Ayuda técnica](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Ayuda-tecnica)

[Deutsch](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/macOS-installieren) · [English](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Install-on-macOS) · [Français](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Installer-sous-macOS) · [Español](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Instalar-en-macOS)

Abre ** → Acerca de este Mac**. Si aparece **Chip: Apple M…**, elige **arm64** (Apple Silicon). Si aparece **Procesador: Intel**, elige **x64**. El paquete de la aplicación indica macOS 13 como mínimo. Consulta también los requisitos que acompañan a la descarga.

[Compilar desde el código fuente](#source)

<a name="install"></a>

## Instalar desde el DMG

1. Descarga el **.dmg** para tu Mac y ábrelo en el Finder.
2. Arrastra **VapiCore.app** a **Aplicaciones**. A continuación, expulsa el volumen desde el Finder.
3. Abre **Aplicaciones → VapiCore**. El primer inicio te pedirá una carpeta de datos con permiso de escritura. También puedes seleccionar un perfil existente en una unidad conectada. [Abrir una carpeta de datos](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/ES-Base-carpeta-de-datos#location)

Si se publica la suma SHA-256, compárala antes de abrir el DMG. En la carpeta de la descarga, ejecuta `shasum -a 256 "VapiCore.dmg"` con el nombre real de tu archivo.

<a name="security"></a>

## Si la aplicación no se abre

- **Aplicación incompatible con este Mac.** Comprueba el chip, la versión de macOS y la arquitectura del DMG. Descarga el paquete que coincida con tu equipo.
- **macOS no puede verificar al desarrollador.** Comprueba el origen y, si se ha publicado, la suma de verificación. Apple explica cómo autorizar una aplicación de confianza en **Ajustes del Sistema → Privacidad y seguridad**. Ante un aviso de software malicioso o de archivo dañado, detente y comprueba la descarga. [Instalar aplicaciones de forma segura en el Mac](https://support.apple.com/es-es/102445)
- **No se pueden guardar datos.** Abre VapiCore desde **Aplicaciones**. Elige una carpeta de datos con permiso de escritura en tu carpeta personal o en otra unidad. La imagen de instalación montada no sirve como ubicación de datos.

<a name="source"></a>

## Compilar VapiCore desde el código fuente

Descarga el código fuente de la versión que quieras del [proyecto VapiCore en GitHub](https://github.com/xXSunfaceXx/VapiCore) y descomprímelo. Abre Terminal en la carpeta que contiene `BUILDING.md`. Ese archivo enumera las herramientas necesarias.

El primer comando comprueba los requisitos sin instalar nada. El segundo te ofrece instalar los paquetes del sistema que falten, pide tu confirmación y genera el paquete. Si ya tienes las herramientas del sistema, puedes omitir `--install`.

```sh
bash build-macos.sh dmg --check
bash build-macos.sh dmg --install
```

La compilación requiere conexión a Internet para descargar las dependencias. Encontrarás el paquete en `out/`. Las compilaciones locales no reciben actualizaciones oficiales de la aplicación. Para actualizar, repite estos pasos con el nuevo código fuente.

[Ayuda técnica](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Ayuda-tecnica)
