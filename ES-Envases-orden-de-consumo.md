# <img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/context-packages.png" width="28" height="28" alt=""> Envases & orden de consumo

[Manual](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Manual-de-usuario) › Recetas & existencias

Un envase es un recipiente individual de un ingrediente, premezcla o líquido. Las cantidades restantes de sus envases forman sus existencias.

<a name="details"></a>

## Ver los envases en los detalles

Abre los detalles desde el menú contextual de un ingrediente, una premezcla o un líquido. Con la gestión de envases activa, cada envase aparece con su propio nombre. Al lado figuran la abreviatura de la caja en el color asignado, la posición y el volumen restante en ml. Para editarlo, abre la gestión de envases desde el menú contextual.

Las filas siguen el orden de consumo. Un punto verde en la primera columna indica qué envase se usará primero. Los envases vacíos figuran con 0 ml. Si hay varios envases, las existencias totales incluyen también los de las demás páginas.

<a name="fields"></a>

## Crear & editar envases

Activa la gestión correspondiente en Inventario y estadísticas. Ingredientes y mezclas preparadas tienen interruptores separados. Después abre la gestión de envases en el menú contextual del elemento.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/add.png" width="20" height="20" alt=""> **Más & nombre**

Más añade un envase al final de la lista. El nombre permite reconocerlo, por ejemplo por su etiqueta. No determina el orden de consumo.

**Capacidad & cantidad restante**

La capacidad es el tamaño del envase. La cantidad restante es el contenido disponible en ml y no puede superar su capacidad.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/context-storage.png" width="20" height="20" alt=""> **Contenedor & posición**

El contenedor es la caja y la posición es el lugar dentro de ella, por ejemplo A3. El color de la caja elegida sigue visible al cerrar la lista. En las tablas principales, la columna de almacenamiento muestra la primera ubicación asignada en el orden de consumo. Un +2 de color al lado indica que hay dos envases más en la caja de ese color. Pasa el puntero por la abreviatura de la caja para ver cada ubicación. Para un envase nuevo de un ingrediente, la aplicación propone la caja y la posición actuales. Puedes cambiar ambas.

**Guardado automático**

VapiCore guarda automáticamente los cambios válidos en tus envases, incluso si seleccionas varios ingredientes, premezclas o líquidos. Usa las flechas para pasar de una entrada a otra.

**Anterior, siguiente & actualizar**

Las flechas cambian entre ingredientes o mezclas seleccionados. Actualizar vuelve a cargar los valores guardados. Atiende los avisos sobre envases sin guardar.

<a name="order"></a>

## ¿Qué envase se consume primero?

Si un envase no basta para una mezcla, se toma el resto de los siguientes. Los vacíos permanecen visibles. Preparar líquido nuevo siempre crea un envase nuevo. Cambiar nombres o lugares no altera el orden.

**Número & asa de arrastre**

Arrastra los envases por el asa. El primero que no esté vacío se consume antes. Con el asa enfocada también puedes usar Alt con Arriba, Abajo, Inicio o Fin.

**Punto verde & Abierto**

Marca automáticamente el primer envase con contenido. Abierto no es un interruptor manual. Cuando se vacía, pasa a estar activo el siguiente con contenido.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/context-remove.png" width="20" height="20" alt=""> **Eliminar envase**

La X elimina el envase tras confirmar. Su contenido restante deja de formar parte del stock. Comprueba la cantidad antes de eliminarlo.

## Capítulos relacionados

- [Gestor de almacenamiento](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/ES-Gestor-de-almacenamiento)
- [Lista de compra & compras](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/ES-Lista-de-compra-compras)
- [Premezclas](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/ES-Premezclas)
- [Líquidos](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/ES-Liquidos)

[Deutsch](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/DE-Gebinde-Verbrauchsreihenfolge) · [English](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/EN-Bottles-consumption-order) · [Français](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/FR-Flacons-ordre-de-consommation) · [Español](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/ES-Envases-orden-de-consumo)
