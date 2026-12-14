# Instalar VapiCore en Linux

[Ayuda técnica](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Ayuda-tecnica)

[Deutsch](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Linux-installieren) · [English](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Install-on-Linux) · [Français](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Installer-sous-Linux) · [Español](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Instalar-en-Linux)

Necesitas un escritorio Linux, un paquete para la arquitectura de tu equipo y una carpeta con permiso de escritura. Los paquetes incluyen lo necesario para ejecutar la aplicación sin instalar Node.js. El comando `uname -m` muestra la arquitectura en la terminal. Elige **x64** para `x86_64` o **arm64** para `aarch64` si hay un paquete disponible.

| Quiero… | Paquete |
| --- | --- |
| instalar desde el centro de software | [Flatpak](#flatpak) |
| iniciar la aplicación desde un solo archivo | [AppImage](#appimage) |
| descomprimir el programa en una carpeta fija | [TAR.GZ](#tar) |
| llevar el programa y mis datos en una memoria USB | [ZIP portátil](#portable) |
| crear mi propio paquete | [Compilar desde el código fuente](#source) |

<a name="flatpak"></a>

## Instalar el Flatpak

1. Descarga el archivo **.flatpak**, ábrelo con el centro de software de tu distribución, como Discover, y pulsa **Instalar**. El sistema debe tener Flatpak configurado. [Configurar Flatpak para tu distribución](https://flatpak.org/setup/)
2. También puedes abrir una terminal en la carpeta de la descarga. Para este ejemplo, cambia el nombre del archivo a `VapiCore.flatpak` y ejecuta:

   ```sh
   flatpak install --user ./VapiCore.flatpak
   flatpak run xyz.vapicore.VapiCore
   ```

3. Tras la instalación, VapiCore aparece en el menú de aplicaciones. Si falta **Freedesktop Platform**, configura el repositorio recomendado en la página de Flatpak para tu distribución y repite la instalación. La descarga de este entorno puede requerir internet. [Paquetes de Flatpak](https://docs.flatpak.org/en/latest/single-file-bundles.html)

**Actualizar un paquete descargado.** El aviso de actualización permite abrir la descarga del paquete nuevo. Ábrelo con el centro de software. Para sustituirlo desde la terminal, cierra VapiCore por completo y ejecuta `flatpak install --user --reinstall ./VapiCore.flatpak` con el archivo nuevo. Vuelve a abrir la carpeta de datos que ya utilizabas.

**¿Está instalado el paquete?** Comprueba la instalación con `flatpak info xyz.vapicore.VapiCore`. Si la entrada del menú falla, ejecuta `flatpak run xyz.vapicore.VapiCore` en una terminal y anota el primer mensaje que impide el inicio.

<a name="appimage"></a>

## Iniciar la AppImage

1. Mueve la **.AppImage** a su ubicación definitiva, por ejemplo, a una carpeta «Aplicaciones» dentro de tu carpeta personal.
2. En las propiedades del archivo, permite su ejecución como programa y haz doble clic en él. Si prefieres usar la terminal, cambia su nombre a `VapiCore.AppImage` y ejecuta estos comandos desde su carpeta:

   ```sh
   chmod u+x ./VapiCore.AppImage
   ./VapiCore.AppImage
   ```

3. Para añadir un acceso al menú, abre **Ajustes → Apariencia → Menú de aplicaciones** en VapiCore y crea la entrada. Si mueves el archivo, inícialo desde la nueva ubicación y vuelve a escribir la entrada.

**¿No se abre ninguna ventana?** Inicia el archivo desde la terminal para ver el error. Si aparece «Permiso denegado», comprueba el permiso de ejecución y prueba con una carpeta del disco interno. Si el mensaje menciona `libfuse.so.2` o FUSE, sigue las instrucciones de tu distribución. También puedes usar Flatpak. [Ayuda de AppImage sobre FUSE](https://docs.appimage.org/user-guide/troubleshooting/fuse.html)

<a name="tar"></a>

## Extraer el TAR.GZ

Extrae todo el archivo **.tar.gz** en una carpeta con permiso de escritura. Abre la carpeta del programa extraído e inicia **VapiCore**. Desde una terminal en esa carpeta puedes usar `./VapiCore`. Mantén los archivos incluidos junto al ejecutable. Puedes crear una entrada en el menú como con la AppImage.

<a name="portable"></a>

## Usar el ZIP portátil en una memoria USB

Extrae el ZIP completo en una unidad con permiso de escritura. En x64, inicia `VapiCore/Linux-x64/VapiCore.AppImage`. Durante la configuración se crea **VapiCore_Data** dentro de la carpeta VapiCore principal, junto a la carpeta del programa. Llévate la carpeta principal completa y cierra la aplicación antes de expulsar la memoria. Si la unidad impide ejecutar programas, inicia VapiCore desde el disco interno y elige la carpeta de datos de la memoria. [Elegir la carpeta de datos](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/ES-Base-carpeta-de-datos#location)

<a name="source"></a>

## Compilar VapiCore desde el código fuente

Descarga el código fuente de la versión que quieras del [proyecto VapiCore en GitHub](https://github.com/xXSunfaceXx/VapiCore) y descomprímelo. Abre un terminal en la carpeta que contiene `BUILDING.md`. Ese archivo enumera las herramientas necesarias.

El primer comando comprueba los requisitos sin instalar nada. El segundo te ofrece instalar los paquetes del sistema que falten, pide tu confirmación y genera el paquete. Si ya tienes las herramientas del sistema, puedes omitir `--install`.

```sh
bash build-linux.sh appimage --check
bash build-linux.sh appimage --install
```

Para otro formato, sustituye `appimage` en ambos comandos por `flatpak`, `tar` para TAR.GZ o `portable` para un ZIP portátil.

La compilación requiere conexión a Internet para descargar las dependencias. Encontrarás el paquete en `out/`. Las compilaciones locales no reciben actualizaciones oficiales de la aplicación. Para actualizar, repite estos pasos con el nuevo código fuente.

[Ayuda técnica](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Ayuda-tecnica)
