# <img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/network-access.png" width="28" height="28" alt=""> Red, ATF & actualizaciones

[Manual](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Manual-de-usuario) › Personalizar

Los datos locales siguen disponibles sin conexión. Permite Internet para consultas ATF, enlaces externos y búsqueda de actualizaciones.

<a name="permission"></a>

## Permitir Internet

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/network-access.png" width="20" height="20" alt=""> **Permitir conexiones & botón inferior**

El interruptor y el icono de Internet de la derecha inferior controlan el mismo permiso. Afecta a VapiCore, no a toda la conexión del ordenador. Sin conexión puedes seguir usando recetas, ingredientes y estadísticas guardados.

<a name="atf"></a>

## Actualizar catálogo ATF

El número de entradas y las fechas indican el estado local. Catálogo y estadísticas pueden haberse actualizado en momentos distintos. Los datos incluidos están disponibles antes de actualizarlos por tu cuenta. La fecha de las estadísticas solo cambia si VapiCore importa al menos una estadística y actualiza todas las estadísticas solicitadas.

Para actualizar los datos de ATF de un aroma, abre «Estadísticas del ingrediente» en su menú contextual. En la pestaña «Curvas ATF», pulsa «Actualizar estadísticas». El aroma debe estar vinculado a ATF y el acceso a Internet debe estar activado. No todas las entradas de ATF contienen estadísticas útiles.

**Aromas & fabricantes**

Actualiza el catálogo público y añade aromas y fabricantes nuevos. No añade automáticamente aromas a tu stock personal. Después puedes elegirlos del catálogo.

**Estadísticas: mis ingredientes**

Carga estadísticas ATF de los aromas vinculados de tu lista. Requiere menos consultas que todo el catálogo. Se indican los aromas sin una coincidencia ATF inequívoca.

**Estadísticas: catálogo completo**

Carga estadísticas de todos los aromas del catálogo local. Sustituye Mis ingredientes como alcance. Puede tardar unos 20 a 30 minutos porque las consultas se espacian. Las estadísticas guardadas se pueden ver sin conexión.

**Actualizar & cancelar**

Elige al menos un alcance y pulsa Actualizar. Todos los interruptores empiezan sin seleccionar. Puedes actualizar el catálogo junto con un alcance de estadísticas. La barra inferior muestra progreso y resultado. Cancelar detiene la descarga y conserva las entradas ya guardadas.

<a name="updates"></a>

## Actualizar VapiCore

El método depende de la edición instalada. Sin servicio de actualización, esta vista no puede iniciar una instalación. Si hay un error, lee el aviso y recarga el estado antes de repetir una instalación de resultado incierto.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/app-update.png" width="20" height="20" alt=""> **Buscar actualizaciones**

Elige Desactivado, diario, semanal o mensual. Buscar ahora inicia una comprobación puntual. Se necesita permiso de Internet y un servicio de actualización disponible para esta edición.

**Origen de las actualizaciones**

El modo automático consulta primero GitHub. Si GitHub no está disponible temporalmente, VapiCore intenta usar la copia configurada en GitLab. Selecciona un proveedor para buscar solo en esa fuente. Si un proveedor indica que hay demasiadas solicitudes, también pueden contar las de otros dispositivos que comparten tu dirección IP pública. Elige la otra fuente o vuelve a intentarlo más tarde. Si la barra inferior muestra un tiempo de espera, se aplica al proveedor afectado.

**Aviso, descarga & instalación**

Abre el aviso de actualización en la barra inferior. La descarga conserva lo que hayas escrito. Si aparece «Reiniciar e instalar», guarda lo que quieras conservar antes de pulsar el botón. Al reiniciar perderás los cambios sin guardar de todas las ventanas.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/fluent/bell_high_contrast.png" width="20" height="20" alt=""> **Flatpak con servicio de actualizaciones**

Haz clic en la campana de la barra inferior y elige «Descargar en el navegador». VapiCore solo verifica la información de la actualización. Cuando termine la descarga, guarda tu trabajo y cierra VapiCore. Abre el archivo .flatpak descargado y confirma la actualización en el instalador del sistema.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/fluent/bell_high_contrast.png" width="20" height="20" alt=""> **Archivo de Linux (.tar.gz)**

Haz clic en la campana de la barra inferior y elige «Guardar archivo como…». VapiCore descarga y verifica el archivo. Elige una carpeta y confirma el nombre del archivo. Guarda tu trabajo y cierra VapiCore. Extrae el archivo .tar.gz en una carpeta nueva y abre VapiCore desde allí. Si usas una entrada en el menú, vuelve a crearla desde la nueva copia. Conserva la carpeta de la base de datos.

**Cancelar**

Mientras VapiCore busca, descarga o verifica una actualización, puedes pulsar «Cancelar» en los ajustes o en la barra inferior para detener la operación. Cancela la descarga de Flatpak en el navegador. El botón «Cancelar» no detiene una instalación en curso.

## Capítulos relacionados

- [Stock, estadísticas & mapa de aromas](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/ES-Stock-estadisticas-mapa-de-aromas)
- [Gestionar fabricantes](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/ES-Gestionar-fabricantes)
- [Debug & diagnóstico](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/ES-Debug-diagnostico)
- [Copias de seguridad & restauración](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/ES-Copias-de-seguridad-restauracion)

[Deutsch](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/DE-Netzwerk-ATF-App-Updates) · [English](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/EN-Network-ATF-app-updates) · [Français](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/FR-Reseau-ATF-mises-a-jour) · [Español](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/ES-Red-ATF-actualizaciones)
