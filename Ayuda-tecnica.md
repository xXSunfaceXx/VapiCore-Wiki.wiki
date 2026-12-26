# <img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/app-update.png" width="28" height="28" alt=""> Ayuda técnica

Elige tu sistema para instalar la aplicación. Si ya tienes VapiCore configurado, puedes ir al problema que te afecta.

[Deutsch](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Technische-Hilfe) · [English](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Technical-Help) · [Français](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Aide-technique) · [Español](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Ayuda-tecnica)

| Sistema | Paquetes y temas |
| --- | --- |
| **[Linux](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Instalar-en-Linux)** | [Flatpak](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Instalar-en-Linux#flatpak) · [AppImage](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Instalar-en-Linux#appimage) · [TAR.GZ](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Instalar-en-Linux#tar) · [Portable ZIP](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Instalar-en-Linux#portable) |
| **[Windows](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Instalar-en-Windows)** | [EXE](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Instalar-en-Windows#installer) · [Portable ZIP](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Instalar-en-Windows#portable) |
| **[macOS](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Instalar-en-macOS)** | [DMG universal · Apple Silicon e Intel](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Instalar-en-macOS#install) |
| **[Resolver un problema](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Solucion-de-problemas)** | Carpeta de datos ausente · Error al guardar · Llave de seguridad · Informe de diagnóstico |

En **Releases → Assets**, elige el paquete para tu sistema operativo.

[GitHub Releases](https://github.com/xXSunfaceXx/VapiCore/releases) · [GitLab Releases](https://gitlab.com/xXSunfaceXx/VapiCore/-/releases)

## Preguntas frecuentes

### ¿Cómo elijo otra carpeta de datos?

Elige otra carpeta válida o una vacía para un perfil nuevo. Lee la pregunta inferior y confirma Cambiar y reiniciar. Los datos actuales no se mueven ni se fusionan con el nuevo perfil.

[Entender la ubicación](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/ES-Base-carpeta-de-datos#location)

### ¿Cómo abro una copia de seguridad ZIP?

Para abrir la copia, extrae todo el ZIP en una carpeta vacía. En el asistente de configuración, pulsa «Importar una base de datos existente» y selecciona la base extraída. Se incluyen tus iconos de categoría y los archivos de idioma importados. El asistente de configuración admite archivos de base de datos de hasta 1 GiB.

[Crear & seleccionar copias](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/ES-Copias-de-seguridad-restauracion#create)

### La aplicación detecta mi tarjeta OpenPGP. ¿Cómo añado su clave pública?

GnuPG necesita el certificado público de la tarjeta en cada equipo. Introduce el PIN en la ventana de GnuPG o en el lector de tarjetas. Inserta la tarjeta y comprueba los dispositivos. Si falta el certificado, pulsa «Elegir archivo de clave pública» y abre el archivo público de la copia de seguridad de tu tarjeta (suele terminar en .asc). PureBoot también permite exportarlo desde el menú de arranque. VapiCore comprueba que coincide con la tarjeta. Pulsa «Importar» para añadirlo al llavero de GnuPG de este equipo. En un equipo nuevo, pulsa «Comprobar clave» si el certificado acompaña a la base de datos. En Windows necesitas GnuPG, incluido en Gpg4win. Comprueba la tarjeta con gpg --card-status. Si no aparece, desconecta otras llaves y cierra las aplicaciones que utilicen el lector.

[Llave física & archivo de clave](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/ES-Contrasena-proteccion-adicional#factor)

### ¿Cómo quito solo una de mis llaves adicionales?

En Protección adicional, elige la opción para quitar llaves. Si tienes varias, marca solo las que quieras quitar. Introduce la contraseña de la base de datos y confirma. VapiCore comprueba las llaves que conservas. Selecciona el archivo de clave existente o confirma la solicitud de cada dispositivo. No necesitas la llave que quitas. La contraseña, la configuración de TOTP y el archivo de clave del disco se mantienen sin cambios.

[Llave física & archivo de clave](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/ES-Contrasena-proteccion-adicional#factor)

### ¿Cómo creo un informe de diagnóstico?

Pulsa Crear informe. Incluye la versión, información del sistema, ajustes técnicos y resúmenes de sucesos. Revisa su contenido antes de compartirlo.

[Compartir un diagnóstico](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/ES-Debug-diagnostico#report)

[Manual](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Manual-de-usuario)
