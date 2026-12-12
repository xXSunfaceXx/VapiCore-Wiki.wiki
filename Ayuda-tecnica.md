# <img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/app-update.png" width="28" height="28" alt=""> Ayuda técnica

Elige tu sistema para instalar la aplicación. Si ya tienes VapiCore configurado, puedes ir al problema que te afecta.

[Deutsch](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Technische-Hilfe) · [English](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Technical-Help) · [Français](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Aide-technique) · [Español](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Ayuda-tecnica)

| Sistema | Paquetes y temas |
| --- | --- |
| **[Linux](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Instalar-en-Linux)** | [Flatpak](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Instalar-en-Linux#flatpak) · [AppImage](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Instalar-en-Linux#appimage) · [TAR.GZ](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Instalar-en-Linux#tar) · [Portable ZIP](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Instalar-en-Linux#portable) |
| **[Windows](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Instalar-en-Windows)** | [EXE](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Instalar-en-Windows#installer) · [Portable ZIP](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Instalar-en-Windows#portable) |
| **[macOS](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Instalar-en-macOS)** | [DMG · Apple Silicon / Intel](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Instalar-en-macOS#install) |
| **[Resolver un problema](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Solucion-de-problemas)** | Carpeta de datos ausente · Error al guardar · Llave de seguridad · Informe de diagnóstico |

Los paquetes publicados aparecen en **Releases → Assets**. Un repositorio privado de GitHub devuelve un error 404 si no tienes acceso. Si GitLab no muestra paquetes, todavía no hay una descarga publicada allí.

[GitHub Releases](https://github.com/xXSunfaceXx/VapiCore/releases) · [GitLab Releases](https://gitlab.com/xXSunfaceXx/VapiCore/-/releases)

## Preguntas frecuentes

### ¿Cómo elijo otra carpeta de datos?

Elige otra carpeta válida o una vacía para un perfil nuevo. Lee la pregunta inferior y confirma Cambiar y reiniciar. Los datos actuales no se mueven ni se fusionan con el nuevo perfil.

[Entender la ubicación](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/ES-Base-carpeta-de-datos#location)

### ¿Cómo abro una copia de seguridad ZIP?

Para abrir la copia, extrae todo el ZIP en una carpeta vacía. En el asistente de configuración, pulsa «Importar una base de datos existente» y selecciona la base extraída. Se incluyen tus iconos de categoría y los archivos de idioma importados. El asistente de configuración admite archivos de base de datos de hasta 1 GiB.

[Crear & seleccionar copias](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/ES-Copias-de-seguridad-restauracion#create)

### La aplicación detecta mi tarjeta OpenPGP. ¿Cómo añado su clave pública?

Inserta la tarjeta e inicia la comprobación de dispositivos. Si VapiCore detecta la tarjeta pero falta su clave pública, pulsa «Elegir archivo de clave pública». Busca el archivo (normalmente .asc) en la copia de seguridad de tu tarjeta. Con PureBoot puedes exportar la clave pública actual desde el menú de arranque. VapiCore compara el archivo con la clave de cifrado de la tarjeta. Pulsa «Importar» para guardar la clave pública correspondiente en el llavero GnuPG de este equipo. La confirmación del archivo usa el tema de VapiCore. Continúa con la tarjeta seleccionada. Si se necesita un PIN, sigue las indicaciones de GnuPG o de tu lector de tarjetas. En un equipo nuevo también puedes elegir el archivo al desbloquear la base de datos.

[Llave física & archivo de clave](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/ES-Contrasena-proteccion-adicional#factor)

### ¿Cómo creo un informe de diagnóstico?

Pulsa Crear informe. Incluye la versión, información del sistema, ajustes técnicos y resúmenes de sucesos. Revisa su contenido antes de compartirlo.

[Compartir un diagnóstico](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/ES-Debug-diagnostico#report)

[Manual](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Manual-de-usuario)
