# Instalar VapiCore en Windows

[Ayuda técnica](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Ayuda-tecnica)

[Deutsch](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Windows-installieren) · [English](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Install-on-Windows) · [Français](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Installer-sous-Windows) · [Español](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Instalar-en-Windows)

Elige el instalador EXE para un PC fijo o el ZIP portátil para una memoria USB o una carpeta de prueba independiente. En **Configuración → Sistema → Acerca de → Tipo de sistema** puedes comprobar la arquitectura. Para un PC Intel o AMD de 64 bits, elige el paquete **x64**.

[Compilar desde el código fuente](#source)

<a name="installer"></a>

## Instalar el EXE y abrir VapiCore desde Inicio

1. Descarga el archivo **.exe** indicado como instalador de Windows y ábrelo.
2. Sigue el asistente y abre **VapiCore** desde el menú Inicio.
3. En la configuración inicial, selecciona una carpeta vacía con permiso de escritura para una base nueva o la carpeta de datos de la que ya tienes. Confirma el cambio en la parte inferior de la ventana si te lo solicita. [Primer inicio y configuración](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/ES-Configurar-desbloquear)

<a name="portable"></a>

## Iniciar el ZIP portátil

1. En el Explorador de archivos, haz clic derecho en el **.zip** y elige **Extraer todo**. Selecciona una carpeta con permiso de escritura en el PC o en la memoria USB.
2. Abre la carpeta extraída. Para x64, inicia `VapiCore\Windows-x64\VapiCore.exe`. Conserva la carpeta **resources** y los demás archivos junto al ejecutable.
3. La configuración portátil crea `VapiCore\VapiCore_Data`. Para cambiar de ordenador, llévate toda la carpeta principal **VapiCore**. Antes de expulsar la memoria, sal también desde el área de notificación si la aplicación sigue activa allí tras cerrar la ventana.

**¿Windows indica que falta un archivo?** Extrae de nuevo el ZIP completo en una carpeta de programa nueva e inicia el ejecutable desde allí. Al abrir solo el EXE desde la vista del ZIP o copiarlo por separado se quedan archivos necesarios en el archivo comprimido.

<a name="verify"></a>

## Comprobar la descarga o un aviso de editor desconocido

SmartScreen puede mostrar un aviso si desconoce al editor. Comprueba el origen de la descarga y, si está disponible, compara la suma SHA-256 del instalador o del ZIP descargado con la publicada para ese archivo exacto. En PowerShell, desde la carpeta de la descarga, puedes usar `Get-FileHash -LiteralPath '.\VapiCore.zip' -Algorithm SHA256`. Sustituye el nombre de ejemplo por el de tu archivo. Descarta la descarga si las sumas difieren. Si un equipo administrado bloquea el programa, consulta a su responsable. [Guía de Microsoft sobre Get-FileHash](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.utility/get-filehash)

<a name="source"></a>

## Compilar VapiCore desde el código fuente

Descarga el código fuente de la versión que quieras del [proyecto VapiCore en GitHub](https://github.com/xXSunfaceXx/VapiCore) y descomprímelo. Abre PowerShell en la carpeta que contiene `BUILDING.md`. Ese archivo enumera las herramientas necesarias.

El primer comando comprueba los requisitos sin instalar nada. El segundo te ofrece instalar los paquetes del sistema que falten, pide tu confirmación y genera el paquete. Si ya tienes las herramientas del sistema, puedes omitir `-Install`.

```powershell
.\build-windows.cmd portable -Check
.\build-windows.cmd portable -Install
```

Para crear el instalador EXE, sustituye `portable` por `nsis` en ambos comandos.

La compilación requiere conexión a Internet para descargar las dependencias. Encontrarás el paquete en `out/`. Las compilaciones locales no reciben actualizaciones oficiales de la aplicación. Para actualizar, repite estos pasos con el nuevo código fuente.

[Ayuda técnica](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Ayuda-tecnica)
