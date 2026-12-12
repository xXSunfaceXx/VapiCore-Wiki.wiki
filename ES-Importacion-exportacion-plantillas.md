# <img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/import.png" width="28" height="28" alt=""> Importación, exportación & plantillas

[Manual](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Manual-de-usuario) › Datos & ayuda

Transfiere listas de aromas y recetas compatibles o usa un CSV propio con el esquema de la plantilla. Revisa siempre la vista previa antes de aplicar los datos.

<a name="sources"></a>

## Elegir origen de importación

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/import.png" width="20" height="20" alt=""> **Importar**

Usa Importar en Ingredientes o Recetas. Elige el origen en el panel. Importar crea entradas guardadas, no una mezcla de líquido.

**Archivo / plantilla & Elegir archivo**

Para listas de aromas y recetas ATF en JSON/CSV, archivos ELR/VCC compatibles, recetas VapiCore y plantillas CSV completadas. El formato se detecta. Si coinciden varios, elige el correcto.

**Carpeta de archivos de recetas**

Elige una carpeta de recetas compatibles para importar en lote. Revisa el resumen e inicia la importación. El pie muestra el progreso. Este modo no sustituye la importación individual de tu plantilla CSV.

**Enlaces de recetas ATF**

Pega un enlace a una receta pública de ATF en cada línea numerada. Puedes desplazarte horizontalmente para leer los enlaces largos. Después, pulsa Importar. Debe estar permitido Internet. Después revisa los aromas y decide si añadirlos a ingredientes o compras.

**Texto ELR & Pegar**

Pega el texto de receta ofrecido por ELR, como Markdown, BBCode, HTML o texto. Pegar lee el portapapeles al pulsarlo. Carga la vista previa y comprueba aromas y porcentajes.

**Imagen QR**

En Importar, elige Imagen QR y selecciona la tarjeta guardada. Una tarjeta de ingrediente abre la vista previa del ingrediente y una de receta abre la de la receta. Revisa los datos y confirma la importación.

<a name="preview"></a>

## Comprender & aplicar la vista previa

**Leídos, Nuevos, Existentes, Duplicados & No válidos**

Estos recuentos distinguen registros leídos de entradas nuevas. Los ingredientes propios no se duplican ni se vuelve a sumar su stock. Los filtros de la tabla pueden seguir ocultándolos.

**Nombres de recetas & coincidencias**

Se omiten las recetas que tienen el mismo nombre, los mismos aromas y los mismos porcentajes. Se conservan tus notas y el tiempo de maceración. Si otra receta usa el mismo nombre, cámbialo en la fila marcada o desmarca esa fila. Al importar una carpeta, estas variantes se renombran automáticamente.

**Seleccionar los aromas que faltan**

La lista muestra los aromas de las recetas seleccionadas que faltan en tus ingredientes. Un aroma que ya figura en tus ingredientes, incluso con 0 ml, se conserva en la receta importada.

**Importar a ingredientes & añadir a compras**

Al importar una receta, los aromas que faltan y están marcados se añaden a tus ingredientes de forma predeterminada. Desactiva esta opción si solo quieres guardar la receta. Puedes añadirlos a la lista de la compra con el otro interruptor.

**Excluir existencias**

Si una importación de proveedor exige confirmar el stock con la gestión de envases activa, puedes importar aromas sin cantidades externas. Tu plantilla CSV dispone de un proceso específico de envases iniciales.

**Aplicar, cancelar & reintentar**

Aplicar guarda la selección revisada. La vista previa no cambia nada. Al cancelar un lote, los archivos confirmados permanecen importados. Lee el resultado y comprueba los pendientes antes de repetir.

<a name="templates"></a>

## Preparar tablas propias

Guarda la hoja deseada como CSV UTF-8. Elige el separador correcto en el programa, no espacios. Una cabecera como Precio/ml debe quedar en una sola celda. ODS, XLSX, listas libres y bloques calculados no se importan directamente como plantillas.

1. Usa una fila por ingrediente. Fabricante y nombre son obligatorios. Deja vacíos los datos opcionales desconocidos y retira totales o cabeceras intermedias.
2. Guarda como CSV. Abre Ingredientes o Recetas, después Importar, Archivo / plantilla y Elegir archivo.
3. Revisa recuentos, columnas ignoradas, contenedores y posibles envases iniciales. Corrige el archivo antes de confirmar la importación.

**Plantilla & idioma**

Abre Plantillas de importación en Ajustes. Elige Ingredientes o Recetas y un idioma. La explicación muestra las cabeceras exactas del CSV descargado. Los cuatro idiomas funcionan independientemente del idioma de la app.

**Descargar plantilla CSV & Explicación**

Descarga y rellena la plantilla vacía o renombra las columnas existentes exactamente como se indica. Cada cabecera ocupa una celda. Abre Explicación para ver el proceso completo.

<a name="ingredient-columns"></a>

## Todas las columnas de la plantilla de ingredientes

Single%, Recomendación% y Max% son tus dosis personales. Renombra una columna genérica de porcentajes solo si tiene ese significado. Densidad, categorías aromáticas y estadísticas ATF no pertenecen a la plantilla actual.

**Fabricante**

Abreviatura o nombre completo del fabricante.

**Nombre del aroma**

Nombre del aroma o de la base. Usa el nombre oficial del aroma para la coincidencia con ATF.

**Tipo**

Aroma, PG, VG, VPG o Nicotina. Si está vacío se usa Aroma.

**Existencias/ml**

Tus existencias totales en ml, por ejemplo 10 o 10 ml. Déjalo vacío si no las conoces.

**Contenedor**

Nombre del contenedor, hasta 24 caracteres. Las asignaciones y los contenedores nuevos se muestran antes de importar.

**Posición**

Posición en el recipiente, hasta 6 letras, cifras o guiones. Sin posición se asigna solo el recipiente.

**Alerta-stock/ml**

Cantidad en ml a partir de la cual la aplicación marca existencias bajas.

**Nota**

Tu nota personal sobre el ingrediente.

**Solo%**

Tu dosis en % al utilizar este aroma solo.

**Máx%**

Tu dosis máxima personal de este aroma en %.

**Recomendado%**

Tu dosis recomendada de este aroma en mezclas, en %.

**Estrellas**

Tu valoración de 0 a 5. Se permiten medias estrellas, por ejemplo 4,5.

**Días de maceración**

Tu tiempo de maceración en días completos, por ejemplo 7.

**Precio/ml**

Precio de 1 ml. Ejemplo: 3,50 por 10 ml equivale a 0,35. Escríbelo sin símbolo de moneda.

**Fecha de compra**

Fecha de compra en formato DD.MM.AAAA, por ejemplo 23.11.2026.

**Vendedor**

Nombre del vendedor al que compraste el ingrediente.

**URL de la tienda**

Dirección web del producto en la tienda.

**Etiquetas**

Separa las etiquetas con comas.

**PG**

Porcentaje de PG del ingrediente. Para VPG y nicotina, indica al menos PG o VG.

**VG**

Porcentaje de VG del ingrediente. PG y VG suman 100. Si falta uno, se calcula.

**Nicotina**

Concentración de nicotina en mg/ml, por ejemplo 20. Rellénalo solo para el tipo Nicotina.

<a name="template-storage"></a>

## Almacenamiento & coincidencias ATF al importar

**Asignación de contenedores en vista previa**

Se asignan nombres únicos de contenedores existentes. Los desconocidos aparecen como nuevos y se crean al aplicar. Revisa la ortografía. Una posición requiere contenedor, pero este puede no tener posición.

**Envase inicial**

Con gestión de envases activa, el stock positivo crea un envase por ingrediente nuevo con el volumen total y su ubicación. No deduce tamaños reales de botellas. En este caso, indicar ubicación requiere stock positivo.

**Coincidencias ATF inequívocas**

La abreviatura del fabricante y el nombre correcto en ATF permiten comparar. Una coincidencia única añade el enlace ATF. Sin coincidencia, se conserva el ingrediente con tu fabricante. Los nombres parecidos no se consideran automáticamente iguales.

<a name="recipe-template"></a>

## Rellenar la plantilla de recetas

Cada fila describe un aroma. Coloca nombre y datos comunes al inicio del grupo. La clave opcional distingue recetas con igual nombre. Los porcentajes corresponden al líquido terminado y no se normalizan al 100 % de aromas. Excluye gramos calculados, mililitros, PG, VG y nicotina de esta plantilla.

**Nombre de la receta**

Nombre de la receta.

**Fabricante**

Abreviatura o nombre completo del fabricante.

**Nombre del aroma**

Nombre del aroma. Usa su nombre oficial para encontrar coincidencias ATF.

**Proporción**

Porcentaje de aroma en el líquido final.

**Días de maceración**

Tu tiempo de maceración en días completos, por ejemplo 7.

**Nota**

Tu nota de receta. Los datos comunes pueden figurar en la primera fila del grupo.

**Identificador de receta**

Para recetas con el mismo nombre. Usa el mismo identificador en todas las filas de una receta.

<a name="export"></a>

## Exportar listas de aromas & recetas

Exportar no publica en ATF ni inicia sesión. Para guardar ingredientes, precios, almacenamiento, existencias y ajustes completos, usa una copia de la base de datos. Premezclas y líquidos terminados no son fórmulas de receta intercambiables.

Para copiar una imagen QR directamente, abre el menú contextual en una única fila seleccionada o en cualquier fila sin seleccionar. Para copiar una de varias filas seleccionadas, quita primero la selección múltiple. Al pegar la tarjeta como archivo, conserva el mismo nombre que el PNG exportado.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/export.png" width="20" height="20" alt=""> **Todos o selección**

Para los archivos ATF, puedes exportar todas las entradas o solo las filas seleccionadas.

**ATF JSON, CSV o JSON + CSV**

Elige el formato. JSON + CSV escribe ambos archivos. Las listas ATF solo incluyen aromas correctamente identificados. Revisa el aviso de entradas omitidas.

**Existencias, costes & notas al exportar aromas**

Estos tres datos opcionales están desactivados inicialmente. Activa solo la información personal que quieras compartir. Exportar aromas no es una copia completa de la base de datos.

**VapiCore JSON para una receta**

Comparte la fórmula de aromas con datos y notas de receta. El volumen objetivo personal, nicotina, PG/VG, existencias y envases no se transmiten como una preparación.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/context-qr-export.png" width="20" height="20" alt=""> **Generar, copiar & guardar QR**

Elige el formato QR en el diálogo de exportación y marca una sola fila de la tabla de recetas. Para compartir la receta directamente, usa la opción de copiar el QR en su menú contextual y pega la tarjeta como imagen. Debajo del código aparecen el nombre de la receta y la lista numerada de aromas con su fabricante y porcentaje. El porcentaje total de aromas aparece debajo de la lista. Haz clic en la tarjeta para copiarla. Una marca verde y la palabra «Copiado» aparecen donde has hecho clic. También puedes guardarla como PNG para compartirla. La exportación QR omite las notas. Si la receta es demasiado grande para un solo código, usa la exportación a un archivo.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/context-qr-export.png" width="20" height="20" alt=""> **Compartir un ingrediente como imagen QR**

Usa la opción de copiar el QR del menú contextual del ingrediente para copiar una tarjeta con su nombre, fabricante, tipo y composición. Para incluir las existencias o la URL de ATF, abre el panel de exportación, elige el formato QR y activa los campos que quieras. Haz clic en la vista previa para copiar la tarjeta o guárdala como PNG.

## Capítulos relacionados

- [Recetas](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/ES-Recetas)
- [Lista de compra & compras](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/ES-Lista-de-compra-compras)
- [Gestor de almacenamiento](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/ES-Gestor-de-almacenamiento)
- [Envases & orden de consumo](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/ES-Envases-orden-de-consumo)
- [Catálogo ATF & estadísticas de aromas](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/ES-Catalogo-ATF-estadisticas-de-aromas)

[Deutsch](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/DE-Import-Export-Vorlagen) · [English](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/EN-Import-export-templates) · [Français](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/FR-Import-export-modeles) · [Español](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/ES-Importacion-exportacion-plantillas)
