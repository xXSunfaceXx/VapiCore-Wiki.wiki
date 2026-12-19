# Diagnosticar y comunicar un problema

[Ayuda técnica](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Ayuda-tecnica)

[Deutsch](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Fehlerdiagnose) · [English](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Troubleshooting) · [Français](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Depannage) · [Español](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Solucion-de-problemas)

<a name="profile"></a>

## Se abre el asistente en lugar de mi base de datos

Conecta la unidad donde guardas la base. Comprueba la letra de unidad o el punto de montaje y elige la **carpeta de datos existente** en el asistente. Confirma el cambio en la parte inferior de la ventana. Si el perfil está protegido, se te pedirá que lo desbloquees. Elige una carpeta vacía si quieres crear una base nueva. [Configuración y desbloqueo](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/ES-Configurar-desbloquear)

**Tengo una copia de seguridad ZIP.** Extrae todo el ZIP en una carpeta vacía. En el asistente, elige la opción para incorporar una base existente y selecciona la base extraída. Se crea una copia. Ten a mano los métodos de desbloqueo correspondientes. [Abrir una copia de seguridad](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/ES-Copias-de-seguridad-restauracion#create)

<a name="storage"></a>

## No se guardan los cambios o el perfil está en uso

Comprueba el espacio disponible, la protección contra escritura y la conexión de la unidad. Cierra cualquier otra sesión de VapiCore que use el mismo perfil, también en el área de notificación. Vuelve a abrirlo una vez. Si VapiCore indica que hay una recuperación pendiente, cierra la aplicación y haz una copia de toda la carpeta del perfil antes de continuar. Mantén juntos la base y sus archivos asociados. [Base y carpeta de datos](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/ES-Base-carpeta-de-datos)

<a name="hardware"></a>

## No se encuentra la llave de seguridad conectada

Comprueba el método elegido. **FIDO2** y **OpenPGP** tienen controles independientes. Conecta la llave directamente y busca los dispositivos en OpenPGP, o consulta la llave en la opción FIDO2 si ese es su tipo.

Para OpenPGP en Linux, el comando `gpg --card-status` indica si GnuPG puede acceder a la tarjeta. Si no existe el comando, instala GnuPG desde el gestor de software de tu distribución. Si el certificado público acompaña a la base de datos, inserta la tarjeta y pulsa **Comprobar clave** al desbloquearla. Si a este equipo le falta el certificado, VapiCore muestra la huella. Confirma la importación al llavero local de GnuPG. Si la base de datos no contiene una copia, selecciona el archivo de clave pública de la tarjeta en VapiCore. Cierra y vuelve a abrir el Flatpak si el agente de GnuPG se inició después de la aplicación. [Llave física y archivo de clave](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/ES-Contrasena-proteccion-adicional#factor)

<a name="update-limit"></a>

## Solo funciona un origen de actualizaciones

¿Funciona GitHub, pero GitLab responde con **HTTP 429**? GitLab ha limitado temporalmente el número de solicitudes. Esto puede afectar a todos los dispositivos que comparten tu dirección IP pública. Elige **GitHub** en [Origen de las actualizaciones](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/ES-Red-ATF-actualizaciones#updates) o espera hasta la hora indicada. Un error genérico del servidor también puede tener otras causas.

<a name="report"></a>

## Comunicar un fallo

1. Anota el sistema operativo, el tipo de paquete, la pantalla, el mensaje exacto y el último paso antes del fallo. Describe qué esperabas que ocurriera.
2. Si VapiCore se abre, entra en **Ajustes → Debug**, genera un informe, revísalo y cópialo o guárdalo. Si falla el arranque, basta con el texto del aviso para empezar. [Informe de diagnóstico](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/ES-Debug-diagnostico#report)
3. Elimina las rutas personales de la salida de la terminal. Conserva en privado tu base, tus archivos de clave, PIN y códigos de recuperación. Elige una de las dos plataformas para comunicar la incidencia. [Incidencias en GitHub](https://github.com/xXSunfaceXx/VapiCore/issues) · [Incidencias en GitLab](https://gitlab.com/xXSunfaceXx/VapiCore/-/issues)

[Ayuda técnica](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Ayuda-tecnica)
