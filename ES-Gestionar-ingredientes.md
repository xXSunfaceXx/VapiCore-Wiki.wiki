# <img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/navigation/Zutaten.png" width="28" height="28" alt=""> Gestionar ingredientes

[Manual](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Manual-de-usuario) › Ingredientes & mezclas

La lista de ingredientes es tu reserva personal. Aquí mantienes los datos de los productos que se usan para calcular volúmenes, pesos, costes y consumo de existencias. Por defecto, solo se ocultan las columnas PG/VG, densidad y URL de ATF. En el menú de columnas puedes elegir qué columnas ver y en qué orden. Se conservan tus ajustes anteriores.

<a name="add"></a>

## Añadir o importar un ingrediente

1. El botón más abre un ingrediente nuevo. También puedes usar Importar para cargar un archivo compatible. Los aromas del catálogo pueden añadirse a tus ingredientes desde la lista de compras.
2. Introduce nombre y fabricante y elige el tipo correcto. Comprueba la composición y añade los datos que necesites, como precio, existencias y notas.
3. Guarda el ingrediente. Detalles muestra sus datos sin editarlos. Utiliza Editar en el menú contextual para cambiarlos después. Al añadir el ingrediente, el formulario se vacía para que puedas introducir el siguiente.

<a name="identity"></a>

## Nombre, fabricante & clasificación

**Nombre & fabricante**

Ambos campos identifican el ingrediente. Selecciona un fabricante de la lista con búsqueda o introduce uno propio. Para obtener una coincidencia ATF única, el fabricante y el nombre del aroma deben corresponder al catálogo.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/star-full.png" width="20" height="20" alt=""> **Valoración**

Valora el ingrediente con estrellas enteras o medias. Sin estrellas significa sin valorar. Esta valoración pertenece al ingrediente y no cambia la de las recetas que lo contienen.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/aroma-category.png" width="20" height="20" alt=""> **Categorías de aromas**

Selecciona una o varias categorías con los interruptores. Sus iconos y nombres ayudan a organizar y filtrar los ingredientes. Gestiona tus categorías propias en el apartado de categorías.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/tags.png" width="20" height="20" alt=""> **Etiquetas**

Separa varias etiquetas libres con comas. Complementan las categorías, por ejemplo con una gama de productos o un criterio de organización propio.

<a name="types"></a>

## Elegir el tipo correcto

**Aroma**

Para productos aromáticos. Este tipo tiene campos de dosificación y maceración propios y puede disponer de estadísticas ATF. Los aromas nuevos empiezan con PG como soporte, que puedes ajustar cuando corresponda.

**Nicotina**

Para una base de nicotina con su concentración real en mg/ml y su proporción PG/VG. El nombre del tipo no significa que el ingrediente contenga nicotina pura.

**PG, VG & VPG**

PG significa propilenglicol puro y VG significa glicerina vegetal pura. VPG es una base premezclada sin nicotina cuya proporción PG/VG debes introducir. Estos tipos no cuentan como aroma.

<a name="composition"></a>

## Composición & peso

**PG % & VG %**

Introduce la proporción del soporte del producto. Al cambiar un porcentaje, el otro se ajusta hasta sumar 100 %. En los tipos PG y VG puros esta proporción es fija.

**Nicotina (mg/ml)**

Este campo aparece para el tipo Nicotina. Describe la concentración de la base comprada o creada, no la concentración deseada para el líquido final.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/density-rho.png" width="20" height="20" alt=""> **Densidad (g/ml)**

La densidad indica cuánto pesa un mililitro del ingrediente. Al añadirlo, VapiCore rellena el valor predeterminado. Si cambias el tipo, la proporción de PG y VG o la concentración de nicotina, VapiCore vuelve a calcular la densidad. Si conoces la densidad de tu producto, puedes introducirla aquí.

<a name="dosage"></a>

## Datos propios & estadísticas ATF

Las curvas muestran con qué frecuencia se usa un ingrediente en cada porcentaje. En «Mis curvas» los datos proceden de tus recetas guardadas y en «Curvas ATF», de las recetas de ATF. Tus valores personales de dosificación son independientes de estos datos.

**Single %**

Tu porcentaje personal para usar el aroma solo. Es una referencia propia, no el porcentaje automático de ese aroma en todas las recetas.

**Recomendado % & Máx. %**

Guarda aquí tu recomendación y tu máximo personales. Los cambios de recetas y las actualizaciones de ATF no sustituyen estos valores por porcentajes de receta.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/steep-days.png" width="20" height="20" alt=""> **Días de maceración, desde & hasta**

El primer campo indica un tiempo de maceración. El segundo añade un límite superior para un intervalo. Este dato no inicia ningún temporizador y es independiente de la maceración de un líquido preparado.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/context-atf.png" width="20" height="20" alt=""> **Valores ATF & estadísticas del ingrediente**

Una coincidencia única en el catálogo puede aportar ya los valores de las columnas ATF. Haz clic derecho en el ingrediente y elige «Estadísticas del ingrediente». En «Mis curvas» puedes ver tus dosis incluso sin conexión. Si el ingrediente está vinculado a ATF, puedes actualizar las estadísticas en «Curvas ATF».

<a name="stock"></a>

## Existencias, aviso & almacenamiento

**Existencias (ml)**

Al añadir un ingrediente, indica cuántos ml tienes. Si la gestión de envases está activada y la cantidad es mayor que cero, al guardar se crea un primer envase con esa cantidad. Añade los siguientes envases desde la gestión de envases. Si está desactivada, puedes modificar las existencias totales en la ficha del ingrediente.

**Aviso de existencias (ml)**

Este umbral indica existencias bajas. El resaltado de la tabla también depende del color de aviso activado en Ajustes. El aviso no realiza pedidos automáticamente.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/context-storage.png" width="20" height="20" alt=""> **Contenedor & posición**

Al añadir el ingrediente, elige un contenedor del gestor de almacenamiento. A continuación puedes indicar una posición, por ejemplo A3. Con la gestión de envases activada, el primer envase ocupa ese lugar. Si indicas 0 ml, VapiCore guarda la ubicación para tu primer envase.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/context-packages.png" width="20" height="20" alt=""> **Gestión de envases**

Ábrela desde el menú contextual para añadir, editar u ordenar cantidades individuales. El consumo sigue el orden de arriba abajo. El primer envase con contenido muestra automáticamente un punto verde y Abierto. No hace falta un interruptor de apertura.

<a name="prices"></a>

## Compras & cálculo del precio

Los costes del calculador utilizan los mililitros necesarios y el precio guardado por ml. Si falta un precio, el coste mostrado puede estar incompleto. Tener existencias no proporciona por sí solo un precio de compra.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/price.png" width="20" height="20" alt=""> **Coste & volumen**

Introduce el coste de compra y el volumen comprado en ml. El precio/ml se calcula con esos valores y cambia mientras escribes. Por ejemplo, 6 por 30 ml da 0,20 por ml.

**Fecha de compra & vendedor**

Estos datos opcionales describen la compra. El vendedor es distinto del fabricante del ingrediente. No modifican su composición.

<a name="notes-links"></a>

## Notas & enlaces

**Nota**

Guarda aquí texto libre sobre el producto, como impresiones personales o datos de procedencia. Las notas de ingredientes son texto simple. El editor con formato de notas de receta es otro campo.

**URL de ATF**

Este enlace identifica la página del aroma en ATF para consultar sus estadísticas. También permite vincular un ingrediente añadido manualmente. Usa el enlace del aroma correcto, no el de una receta.

**URL de la tienda**

El enlace de la tienda indica dónde comprar el producto. No se utiliza para buscar coincidencias ATF y se guarda separado de la URL de ATF.

<a name="actions"></a>

## Filtros & acciones contextuales

La búsqueda y los filtros de tipo, fabricante, valoración, categoría y almacenamiento acotan la lista. Combínalos para encontrar, por ejemplo, aromas de un fabricante en una caja concreta. Los filtros no cambian existencias ni asignaciones.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/context-edit.png" width="20" height="20" alt=""> **Edición múltiple**

Marca varios ingredientes y elige su ubicación en el menú contextual. Si gestionas envases, todos los envases de esos ingredientes se trasladan al contenedor elegido y conservan sus posiciones. Si un ingrediente aún no tiene envases, se propone ese contenedor al añadir el primero. Quitar el contenedor también borra las posiciones. Puedes cambiar en grupo las estrellas, categorías y precios. Sin gestión de envases, puedes ajustar directamente las existencias.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/context-shopping.png" width="20" height="20" alt=""> **Añadir a la lista de compras**

Añade los ingredientes seleccionados como recordatorios de compra. Esto no crea existencias. Utiliza después la lista para planificar o registrar la compra.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/context-aroma-map.png" width="20" height="20" alt=""> **Abrir en el mapa de aromas**

Con el mapa de aromas activado puedes examinar directamente un aroma y sus conexiones en recetas. El mapa analiza tus recetas guardadas.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/import.png" width="20" height="20" alt=""> **Importar & exportar**

Las herramientas de la tabla abren el diálogo de intercambio correspondiente. Una selección limita la exportación a esas entradas. Revisa formato y alcance en el diálogo de exportación. Los archivos compatibles muestran primero una vista previa de importación.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/context-remove.png" width="20" height="20" alt=""> **Eliminar & anular selección**

Eliminar quita las entradas afectadas tras confirmar. Anular selección solo quita las marcas. Las preparaciones ya guardadas siguen siendo registros independientes.

## Capítulos relacionados

- [Conceptos básicos](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/ES-Conceptos-basicos)
- [Interfaz & tablas](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/ES-Interfaz-tablas)
- [Calculador](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/ES-Calculador)
- [Calculador de bases](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/ES-Calculador-de-bases)

[Deutsch](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/DE-Zutaten-verwalten) · [English](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/EN-Managing-ingredients) · [Français](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/FR-Gerer-les-ingredients) · [Español](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/ES-Gestionar-ingredientes)
