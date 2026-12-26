# <img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/user-database.png" width="28" height="28" alt=""> Configurar & desbloquear

[Manual](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Manual-de-usuario) › Primeros pasos

La configuración define la carpeta de datos y la protección de tu base de datos. Después eliges las funciones que quieres utilizar.

<a name="start"></a>

## Idioma, aspecto & ubicación

Si has movido el perfil completo, selecciona la carpeta de datos en su nueva ubicación o pulsa «Elegir base de datos» y abre el archivo de la base en la subcarpeta profile. Confirma el cambio en la barra inferior. Si la carpeta anterior está vacía o se ha eliminado, elige una carpeta de datos vacía. Tras reiniciar, podrás crear allí una base o importar una copia de un archivo de base de datos guardado por separado.

**Idioma & paleta**

La configuración inicial usa la paleta Medianoche. Elige el idioma y la paleta en la parte superior. Si eliges otra carpeta para una base de datos nueva, se conserva la paleta al reiniciar. Usa Ctrl y la rueda del ratón para ajustar el tamaño.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/database-folder.png" width="20" height="20" alt=""> **Elegir carpeta de datos**

Elige una carpeta vacía para una base de datos nueva o la carpeta de datos de una base existente. Puedes cambiar de carpeta o importar una base de datos incluso después de introducir una contraseña. Si has empezado a configurar TOTP, desactiva primero esa opción. Confirma el cambio de carpeta en la barra inferior.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/user-database.png" width="20" height="20" alt=""> **Incorporar una base existente**

Elige una base de datos existente para copiarla en la carpeta nueva. Si está protegida, usa sus propias credenciales. La contraseña que introdujiste para una base de datos nueva no se aplicará a la copia.

<a name="create"></a>

## Nueva base de datos

Si la configuración TOTP caduca, reiníciala con el botón ofrecido y utiliza el secreto nuevo. Siguiente permanece desactivado hasta confirmar que guardaste los nuevos códigos de recuperación.

**Nombre de la base**

Asigna un nombre reconocible a la nueva base. Más adelante podrás gestionar su nombre y ubicación en Base de datos.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/database-encrypt.png" width="20" height="20" alt=""> **Cifrado, contraseña & confirmación**

El cifrado está desactivado al crear una base de datos. Para protegerla, activa el cifrado e introduce dos veces tu contraseña. Elige una contraseña larga y única o una frase larga de palabras aleatorias y guárdala en un lugar seguro.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/totp-authenticator.png" width="20" height="20" alt=""> **Configurar TOTP**

Con el cifrado activado, también puedes configurar un código temporal. Escanea el QR con tu aplicación de autenticación o introduce el secreto mostrado. Escribe el código actual de seis cifras y guarda los códigos de recuperación que aparecen después.

**Siguiente, Atrás & Iniciar VapiCore**

Siguiente abre la selección de funciones. La flecha izquierda vuelve al paso anterior. Elige las funciones y termina con Iniciar VapiCore. Puedes empezar sin funciones opcionales y activarlas después.

<a name="unlock"></a>

## Abrir una base protegida

1. Introduce la contraseña de la base de datos. Si has configurado varias llaves, elige la que tengas a mano. Para este paso basta la contraseña y uno de los archivos de clave o dispositivos registrados.
2. Pulsa Desbloquear base de datos. Si TOTP está activado, aparecerá otro campo para el código actual o un código de recuperación sin usar.
3. Confirma de nuevo. La flecha izquierda vuelve a la contraseña. Si introduces varios códigos incorrectos, espera a que finalice el tiempo indicado.

## Capítulos relacionados

- [Base & carpeta de datos](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/ES-Base-carpeta-de-datos)
- [Contraseña & protección adicional](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/ES-Contrasena-proteccion-adicional)
- [Stock, estadísticas & mapa de aromas](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/ES-Stock-estadisticas-mapa-de-aromas)
- [Aspecto & manejo](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/ES-Aspecto-manejo)

[Deutsch](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/DE-Einrichten-entsperren) · [English](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/EN-Setup-unlock) · [Français](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/FR-Configurer-deverrouiller) · [Español](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/ES-Configurar-desbloquear)
