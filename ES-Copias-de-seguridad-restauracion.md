# <img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/backup.png" width="28" height="28" alt=""> Copias de seguridad & restauración

[Manual](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Manual-de-usuario) › Datos & ayuda

Las copias conservan un estado anterior de la base. Restaurar sustituye el estado actual por la copia seleccionada.

<a name="create"></a>

## Crear & seleccionar copias

Para abrir la copia, extrae todo el ZIP en una carpeta vacía. En el asistente de configuración, pulsa «Importar una base de datos existente» y selecciona la base extraída. Se incluyen tus iconos de categoría y los archivos de idioma importados. El asistente de configuración admite archivos de base de datos de hasta 1 GiB.

La aplicación conserva las siete copias gestionadas más recientes. Las nuevas pueden sustituir a las antiguas. Copia también los estados importantes en otro lugar seguro. Si se interrumpe un cambio de protección, VapiCore comprueba las copias de seguridad al volver a abrir la base de datos. Si has desactivado el cifrado y sigue apareciendo un aviso, elige «Descifrar las copias con la contraseña anterior» en el apartado de la contraseña de la base de datos. Introduce la contraseña anterior.

**Crear ZIP**

Elige un nombre de archivo y dónde guardarlo, por ejemplo, en una memoria USB. El ZIP incluye la base de datos actual y las instrucciones en README.txt. Al extraerlo, deja la base de datos y su archivo .access.json en la misma carpeta si el ZIP lo incluye. Si la base está cifrada, seguirá cifrada.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/backup.png" width="20" height="20" alt=""> **Copias automáticas**

Elige Desactivado, cada hora, diario, semanal o mensual. Las bases nuevas usan mensual. Las copias automáticas requieren la aplicación abierta y desbloqueada. La programación no sustituye a otra copia en una unidad distinta.

**Guardar copia ahora & actualizar**

Guardar copia ahora guarda el estado actual aunque la opción automática esté desactivada. Actualizar recarga la lista. Copia disponible indica fecha, tamaño y cifrado.

<a name="restore"></a>

## Restaurar o eliminar

Abre las copias con una versión compatible de VapiCore. Una versión antigua puede no leer un formato nuevo. Al cambiar contraseñas o claves, conserva las necesarias para las copias externas antiguas. Si el mensaje de recuperación persiste tras reiniciar, cierra la aplicación y copia toda la carpeta de datos. Trabaja solo con copias. Para una copia SQLCipher o SQLite, copia un único archivo candidato en una carpeta vacía con el nombre Rescate.db. Copia a su lado el archivo del factor correspondiente como Rescate.db.access.json. En el asistente de un perfil nuevo, selecciona el archivo de la base de datos y ábrelo con las credenciales de esa copia. Comprueba los datos antes de mover otros archivos. Si dudas de la correspondencia o la copia utiliza el formato cifrado antiguo, conserva todo y contacta con soporte.

1. Elige la copia por su fecha. Guarda primero el estado actual si lo necesitas, porque restaurar reemplaza los cambios posteriores.
2. Pulsa Restaurar y confirma en la barra inferior para cargar la copia. La restauración descarta los cambios sin guardar de todas las ventanas. Si cancelas, los conservarás. Tras restaurar una base de datos protegida, tendrás que volver a desbloquearla. Si usas protección adicional y falta el archivo .access.json o ha cambiado, VapiCore detiene la restauración antes de sustituir la base de datos. Deja la aplicación abierta, vuelve a colocar el archivo .access.json de tu base de datos actual junto a ella e inténtalo de nuevo.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/context-remove.png" width="20" height="20" alt=""> **Eliminar copia seleccionada**

Eliminar afecta solo a la copia seleccionada. Confirma o cancela la pregunta inferior. Este botón no puede eliminar la base activa.

## Capítulos relacionados

- [Base & carpeta de datos](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/ES-Base-carpeta-de-datos)
- [Contraseña & protección adicional](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/ES-Contrasena-proteccion-adicional)
- [Restablecer datos seleccionados](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/ES-Restablecer-datos-seleccionados)

[Deutsch](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/DE-Sicherungen-Wiederherstellung) · [English](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/EN-Backups-restore) · [Français](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/FR-Sauvegardes-restauration) · [Español](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/ES-Copias-de-seguridad-restauracion)
