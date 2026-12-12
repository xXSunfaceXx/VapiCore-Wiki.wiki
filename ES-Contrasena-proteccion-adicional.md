# <img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/database-encrypt.png" width="28" height="28" alt=""> Contraseña & protección adicional

[Manual](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Manual-de-usuario) › Datos & ayuda

La contraseña cifra la base. TOTP protege el acceso dentro de la aplicación. Un archivo de clave o una llave física compatible puede complementar la contraseña de la base.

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

Conecta una llave FIDO2 compatible e inicia la comprobación. Introduce el PIN de usuario de la llave en la ventana aparte. Durante la configuración, la llave puede parpadear dos veces. El primer toque la registra y el segundo confirma el nuevo acceso. Al desbloquear la base de datos más adelante, VapiCore solicita una sola confirmación a la llave registrada.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/openpgp.png" width="20" height="20" alt=""> **OpenPGP & comprobar dispositivos**

Inserta la tarjeta e inicia la comprobación de dispositivos. Si VapiCore detecta la tarjeta pero falta su clave pública, pulsa «Elegir archivo de clave pública». Busca el archivo (normalmente .asc) en la copia de seguridad de tu tarjeta. Con PureBoot puedes exportar la clave pública actual desde el menú de arranque. VapiCore compara el archivo con la clave de cifrado de la tarjeta. Pulsa «Importar» para guardar la clave pública correspondiente en el llavero GnuPG de este equipo. La confirmación del archivo usa el tema de VapiCore. Continúa con la tarjeta seleccionada. Si se necesita un PIN, sigue las indicaciones de GnuPG o de tu lector de tarjetas. En un equipo nuevo también puedes elegir el archivo al desbloquear la base de datos.

**Confirmar la protección**

Comprueba la llave y confirma el aviso sobre su conservación. VapiCore aplica el cambio. En Protección adicional puedes ver los métodos activos.

**Quitar las llaves adicionales**

Introduce la contraseña actual de la base y confirma para quitar todas las llaves adicionales registradas. La base sigue protegida por contraseña. Se conserva tu archivo de clave.

<a name="lock"></a>

## Bloquear la aplicación

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/footer-lock.png" width="20" height="20" alt=""> **Botón de bloqueo & menú de bandeja**

Bloquear en Base de datos, el candado inferior y la acción de bandeja usan el mismo proceso. Guarda o descarta los cambios pendientes indicados. Desbloquear requiere contraseña, clave adicional y TOTP si están configurados.

## Capítulos relacionados

- [Configurar & desbloquear](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/ES-Configurar-desbloquear)
- [Aspecto & manejo](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/ES-Aspecto-manejo)
- [Base & carpeta de datos](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/ES-Base-carpeta-de-datos)
- [Copias de seguridad & restauración](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/ES-Copias-de-seguridad-restauracion)

[Deutsch](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/DE-Passwort-zusatzlicher-Schutz) · [English](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/EN-Password-additional-protection) · [Français](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/FR-Mot-de-passe-protection-supplementaire) · [Español](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/ES-Contrasena-proteccion-adicional)
