# <img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/database-encrypt.png" width="28" height="28" alt=""> Contraseña & protección adicional

[Manual](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Manual-de-usuario) › Datos & ayuda

La contraseña cifra la base. TOTP protege el acceso dentro de la aplicación. Un archivo de clave o una llave física compatible puede complementar la contraseña de la base. Puedes cambiar la protección y crear copias de seguridad sin cerrar los borradores de las calculadoras. Las copias solo incluyen los datos guardados.

<a name="password"></a>

## Contraseña de la base

Un cambio confirmado permanece aunque canceles un paso posterior. Las copias antiguas fuera de la aplicación conservan su protección anterior. Atiende los avisos sobre copias de seguridad tras cambiar la contraseña.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/database-encrypt.png" width="20" height="20" alt=""> **Activar cifrado & cambiar contraseña**

Activar requiere una contraseña nueva y su confirmación. Cambiarla también exige la actual. Siguiente aplica el cambio validado. Cancelar descarta la entrada. Usa una contraseña larga y única y guárdala de forma segura.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/database-decrypt.png" width="20" height="20" alt=""> **Quitar cifrado**

Esta decisión deja la base sin cifrar. Primero deben retirarse TOTP y las claves adicionales activas. La aplicación guía los pasos necesarios. Se exige la contraseña y una confirmación expresa para quitar el cifrado.

<a name="totp"></a>

## Autenticación & códigos de recuperación

TOTP no es una clave de cifrado adicional para una copia del archivo de la base. Un código de recuperación tampoco sustituye a un archivo de clave o una llave física perdidos.

1. Elige Configurar TOTP y confirma la contraseña actual. Sustituir un TOTP existente también requiere su código actual o uno de recuperación válido.
2. Escanea el código QR o introduce la clave de configuración en tu aplicación de autenticación. Escribe el código actual de seis cifras en VapiCore y pulsa Siguiente.
3. Guarda los códigos de recuperación por separado y de forma segura. Confirma que los has guardado y pulsa Activar TOTP. A partir de ese momento se usará el nuevo autenticador. Cada código de recuperación se puede usar una sola vez.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/totp-authenticator.png" width="20" height="20" alt=""> **Cambiar & desactivar TOTP**

Al cambiar de autenticador, abre Explicación para ver hasta cuándo sigue siendo válido el anterior. Para desactivar TOTP, introduce tu contraseña y un código actual o de recuperación.

<a name="factor"></a>

## Llave física & archivo de clave

Al crear el ZIP se incluye automáticamente el archivo auxiliar necesario para el desbloqueo. Guarda por separado tu archivo de clave personal o tu llave física.

**Método & contraseña actual**

Abre Llave de hardware y archivo de clave con la base desbloqueada. Introduce la contraseña actual y elige el método que deseas añadir. Si añades una llave FIDO2 o una tarjeta OpenPGP además del archivo de clave, podrás elegir entre los métodos al desbloquear.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/keyfile.png" width="20" height="20" alt=""> **Crear o elegir un archivo de clave**

Activa Crear archivo de clave para generar uno o elige uno existente con Comprobar clave. Guarda una copia segura separada de la base. Modificar su contenido después lo inutiliza como esa clave.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/fido.png" width="20" height="20" alt=""> **Consultar la llave FIDO2**

Conecta una llave FIDO2 compatible e inicia la comprobación. Introduce el PIN de usuario de la llave en la ventana aparte. En la ventana del PIN de VapiCore, haz clic derecho en el campo para ver «Pegar». Durante la configuración, la llave puede parpadear dos veces. El primer toque la registra y el segundo confirma el nuevo acceso. Al desbloquear la base de datos más adelante, VapiCore solicita una sola confirmación a la llave registrada. En el diálogo Seguridad de Windows, elige la llave de seguridad externa. Windows guarda una credencial en la llave durante la configuración. Si cancelas, la credencial puede permanecer en la llave. La protección de la base de datos solo cambia cuando confirmas en VapiCore.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/openpgp.png" width="20" height="20" alt=""> **OpenPGP & comprobar dispositivos**

GnuPG necesita el certificado público de la tarjeta en cada equipo. Introduce el PIN en la ventana de GnuPG o en el lector de tarjetas. Inserta la tarjeta y comprueba los dispositivos. Si falta el certificado, pulsa «Elegir archivo de clave pública» y abre el archivo público de la copia de seguridad de tu tarjeta (suele terminar en .asc). PureBoot también permite exportarlo desde el menú de arranque. VapiCore comprueba que coincide con la tarjeta. Pulsa «Importar» para añadirlo al llavero de GnuPG de este equipo. En un equipo nuevo, pulsa «Comprobar clave» si el certificado acompaña a la base de datos. En Windows necesitas GnuPG, incluido en Gpg4win. Comprueba la tarjeta con gpg --card-status. Si no aparece, desconecta otras llaves y cierra las aplicaciones que utilicen el lector.

**Guardar la clave pública con la base de datos**

Esta opción está activada al configurar la tarjeta. VapiCore guarda el certificado público en el archivo .access.json junto a la base de datos. Lleva ambos archivos o crea una copia ZIP de la base de datos. El certificado puede contener un nombre y una dirección de correo electrónico. En el nuevo equipo, inserta la tarjeta, pulsa «Comprobar clave» y confirma la importación si se solicita. Después, desbloquea la base con la tarjeta y la contraseña de siempre. Si el certificado no acompaña a la base, puedes elegir su archivo público al desbloquearla. En la protección adicional puedes cambiar esta opción para una tarjeta ya configurada. Las copias anteriores conservan su contenido original.

**Confirmar la protección**

Comprueba la llave y confirma el aviso sobre su conservación. VapiCore aplica el cambio. En Protección adicional puedes ver los métodos activos.

**Quitar las llaves adicionales**

En Protección adicional, elige la opción para quitar llaves. Si tienes varias, marca solo las que quieras quitar. Introduce la contraseña de la base de datos y confirma. VapiCore comprueba las llaves que conservas. Selecciona el archivo de clave existente o confirma la solicitud de cada dispositivo. No necesitas la llave que quitas. La contraseña, la configuración de TOTP y el archivo de clave del disco se mantienen sin cambios.

<a name="lock"></a>

## Bloquear la aplicación

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/footer-lock.png" width="20" height="20" alt=""> **Botón de bloqueo & menú de bandeja**

Puedes bloquear VapiCore desde los ajustes de la base de datos, el candado de la barra inferior o el menú de la bandeja del sistema. El bloqueo descarta los cambios sin guardar de todas las ventanas sin pedir confirmación. Guarda antes lo que quieras conservar. Para desbloquear, usa tu contraseña y las claves o códigos adicionales que hayas configurado.

## Capítulos relacionados

- [Configurar & desbloquear](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/ES-Configurar-desbloquear)
- [Aspecto & manejo](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/ES-Aspecto-manejo)
- [Base & carpeta de datos](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/ES-Base-carpeta-de-datos)
- [Copias de seguridad & restauración](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/ES-Copias-de-seguridad-restauracion)

[Deutsch](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/DE-Passwort-zusatzlicher-Schutz) · [English](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/EN-Password-additional-protection) · [Français](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/FR-Mot-de-passe-protection-supplementaire) · [Español](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/ES-Contrasena-proteccion-adicional)
