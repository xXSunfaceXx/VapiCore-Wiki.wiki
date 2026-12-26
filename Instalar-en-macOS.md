# Instalar VapiCore en macOS

[Ayuda técnica](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Ayuda-tecnica)

[Deutsch](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/macOS-installieren) · [English](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Install-on-macOS) · [Français](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Installer-sous-macOS) · [Español](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Instalar-en-macOS)

<a name="install"></a>

**VapiCore 0.2.5 Beta** requiere macOS 13 o posterior. Descarga `VapiCore-0.2.5-beta-darwin-universal.dmg` tanto para Mac con Apple Silicon como para Mac con procesador Intel.

**Actualizar desde la versión 0.2.4 Beta** · [Busca actualizaciones en VapiCore](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/ES-Red-ATF-actualizaciones#updates). La versión para Intel descarga `VapiCore-0.2.5-beta-darwin-x64.dmg`. Es una copia idéntica del DMG universal. Solo necesitas uno de los dos archivos.

**Versiones anteriores** · La versión 0.2.4 Beta ofrece dos paquetes distintos. Abre ** → Acerca de este Mac** para identificar el procesador. Elige **arm64** para Apple Silicon o **x64** para Intel. Consulta los requisitos de la versión que vayas a descargar. Si aún usas la versión 0.2.2 o 0.2.3, instala esta actualización de forma manual.

> **Versión experimental** · Las pruebas de configuración y desbloqueo con [FIDO2 y OpenPGP](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/ES-Contrasena-proteccion-adicional#factor) en Mac han sido limitadas. Si [notificas un problema](https://github.com/xXSunfaceXx/VapiCore/issues), indica el procesador del Mac, la versión de macOS y el modelo de la llave de seguridad. No compartas códigos PIN, archivos de clave ni datos personales.

[Compilar desde el código fuente](#source)

## Instalar desde el DMG

1. Descarga el DMG de [GitHub](https://github.com/xXSunfaceXx/VapiCore/releases) o [GitLab](https://gitlab.com/xXSunfaceXx/VapiCore/-/releases).
2. Compara la suma de verificación del archivo descargado con la entrada correspondiente de `SHA256SUMS`. Abre Terminal en la carpeta de descargas y usa el nombre real del archivo. Si las sumas no coinciden, detén la instalación.

   ```sh
   shasum -a 256 "VapiCore-0.2.5-beta-darwin-universal.dmg"
   ```

3. Abre el DMG en el Finder. Arrastra **VapiCore.app** a **Aplicaciones**. A continuación, expulsa el volumen desde el Finder.
4. Abre **Aplicaciones → VapiCore**. El primer inicio te pedirá una carpeta de datos con permiso de escritura. También puedes seleccionar un perfil existente en una unidad conectada. [Abrir una carpeta de datos](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/ES-Base-carpeta-de-datos#location)

<a name="security"></a>

## Si la aplicación no se abre

- **Aplicación incompatible con este Mac.** Comprueba que tienes macOS 13 o posterior. Para versiones anteriores de VapiCore, verifica que el paquete corresponda al procesador de tu Mac.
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
