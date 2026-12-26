# <img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/navigation/Rechner.png" width="28" height="28" alt=""> Calculador

[Manual](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Manual-de-usuario) › Ingredientes & mezclas

Usa el calculador para desarrollar una receta, calcular sus cantidades y decidir si al guardar se registra solo la fórmula o también una preparación.

<a name="start"></a>

## Calcular una receta

1. Introduce el volumen objetivo en ml y la concentración de nicotina deseada. Define la proporción PG/VG con los campos de porcentaje de las filas PG y VG.
2. Elige las bases necesarias de tu lista de ingredientes. Añade filas de aromas con más, selecciona un aroma en cada una e introduce su porcentaje.
3. Comprueba la fila de totales y los mensajes de la barra inferior. Pon nombre a la receta y añade, si lo deseas, valoración, días de maceración, categorías, etiquetas y notas.
4. Deja desactivadas las opciones de preparación para guardar solo la fórmula. Activa la opción correspondiente para registrar una preparación y pulsa el icono de guardar.

<a name="targets"></a>

## Mezcla objetivo & proporción del soporte

**Cantidad (ml)**

El volumen objetivo es el volumen total deseado del líquido terminado. Cambiarlo escala las cantidades sin modificar los porcentajes de aroma. En modo premezcla sigue siendo el volumen del líquido que se obtendrá después.

**Nicotina (mg/ml)**

Introduce la concentración deseada del líquido final. Si la base de nicotina elegida tiene una concentración demasiado baja o aporta demasiado PG o VG para la mezcla deseada, la calculadora la marca en rojo y muestra 0 ml para esa base. Un mensaje al pie de la ventana te indica que elijas una base adecuada. En el modo «Solo con nicotina», el campo está bloqueado y la mezcla determina la concentración final.

**Campos de porcentaje PG & VG**

Estos campos fijan la proporción objetivo de todo el líquido. No indican las cantidades individuales de PG y VG puros que debes añadir. El calculador cuenta el soporte de los aromas y las bases de nicotina y calcula solo lo que falta.

<a name="recipe-data"></a>

## Nombre & datos de la receta

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/recipe-name.png" width="20" height="20" alt=""> **Nombre de receta**

Es necesario un nombre para guardar. Mantener el nombre de una receta abierta modifica esa entrada. Un nombre nuevo guarda una receta nueva. Para cambiar únicamente el nombre, utiliza la acción correspondiente de la lista.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/search.png" width="20" height="20" alt=""> **Lupa del nombre de receta**

La lupa abre tu lista de recetas con búsqueda. Elige una para cargarla en el calculador. Reemplazar un borrador modificado puede requerir confirmación. Después comprueba que todos los ingredientes necesarios estén seleccionados.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/star-full.png" width="20" height="20" alt=""> **Valoración**

Las estrellas valoran la receta, no sus aromas individuales. Puedes usar estrellas enteras y medias. La valoración de la receta también permite filtrar el análisis del mapa de aromas.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/steep-days.png" width="20" height="20" alt=""> **Días de maceración**

Este valor pertenece a la receta y aporta el tiempo de maceración al registrar una preparación. Introducir días no crea líquido ni consume existencias.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/tags.png" width="20" height="20" alt=""> **Etiquetas & categorías de aromas**

Separa las etiquetas con comas. Puedes seleccionar varias categorías en su menú. Estas asignaciones pertenecen a la receta y no se copian automáticamente a sus ingredientes.

<a name="ingredient-rows"></a>

## Elegir ingredientes & porcentajes

**Campo de ingrediente**

Pulsa el campo de ingrediente de una fila. Busca un ingrediente y filtra por tipo y fabricante si lo necesitas. La lista contiene tus propios ingredientes. La entrada elegida muestra fabricante, nombre y existencias disponibles. En las bases de nicotina, tanto la lista como el campo muestran también la concentración de la base en mg/ml.

**Tipo**

El tipo depende del ingrediente elegido. Las filas fijas de bases requieren el tipo correspondiente. En una fila añadida puedes elegir un ingrediente permitido, como un aroma u otra base.

**% de un ingrediente añadido**

Introduce la proporción de este ingrediente en la mezcla objetivo. En 100 ml, un 2 % equivale a 2 ml. Vaciar el porcentaje lo convierte en 0. Cambiar un porcentaje de receta no modifica los valores propios Single, recomendado o máximo del ingrediente. La calculadora marca los ingredientes que faltan y los excluye de la vista previa. El volumen total, el peso y los porcentajes corresponden a los demás ingredientes. Si falta la base de nicotina, el total indica la concentración que se alcanza sin ella. Vuelve a comprobar los valores después de elegir el ingrediente.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/add.png" width="20" height="20" alt=""> **Más & X**

Más añade una fila. La X pequeña elimina solo esa fila del borrador, no el ingrediente de tu lista. Las filas fijas se mantienen según el modo de mezcla elegido.

<a name="columns"></a>

## Leer las columnas calculadas

**Aroma**

Esta columna muestra la aportación de aroma de cada fila a la mezcla objetivo. PG, VG, VPG y base de nicotina no aportan aroma en este cálculo y muestran un marcador.

**mg/ml**

El valor de cada fila es su aportación a la concentración de nicotina de la mezcla objetivo. No es la concentración del frasco de base elegido. El total indica la concentración obtenida.

**PG % & VG %**

Las columnas calculadas muestran la aportación de cada ingrediente a la proporción PG/VG total. Incluyen el PG o VG que ya aportan los aromas y las bases de nicotina.

**ml & g o mg**

ml es el volumen calculado de esa fila. El peso se obtiene con ese volumen y la densidad del ingrediente elegido. Selecciona la unidad global g o mg y el redondeo en Valores predeterminados.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/price.png" width="20" height="20" alt=""> **Totales & coste**

La fila de totales resume volumen, peso, aroma, nicotina y proporciones del soporte. El coste usa los precios guardados. Un signo ≥ delante indica que solo se incluyen los costes conocidos. Sin información suficiente no se puede mostrar un precio.

<a name="special-modes"></a>

## Modos especiales de mezcla

Solo con nicotina y Solo con base VPG se excluyen entre sí. Ninguno está disponible en modo premezcla. Revisa las filas adicionales incompatibles y elimínalas si es necesario antes de guardar.

**Solo con nicotina**

Este modo utiliza aromas y base de nicotina sin añadir PG, VG ni VPG. La base completa el volumen objetivo restante. La concentración y la proporción del soporte resultan de esa mezcla. Mientras está activo, el modo VPG queda desactivado.

**Solo con base VPG**

La base VPG elegida completa el volumen objetivo restante. La proporción PG/VG real resulta de todos los ingredientes. Al desactivar el modo se elimina su selección VPG específica. Un ingrediente VPG añadido como fila normal independiente es distinto.

<a name="premix"></a>

## Calcular una premezcla

Una fórmula de premezcla y sus existencias preparadas son cosas distintas. Preparar premezcla registra existencias de concentrado. La premezcla no inicia un temporizador de maceración de líquido. El líquido final se crea al mezclar después con esa premezcla.

**Modo premezcla**

El modo premezcla calcula el concentrado para el volumen final de líquido indicado. No completa ese volumen con PG y VG. Con un objetivo de 100 ml y un 10 % total de aroma, los aromas producen 10 ml de concentrado.

**Permitir nicotina**

Una premezcla sin nicotina solo contiene aromas. El campo de nicotina de la mezcla objetivo aparece en gris. Activa esta opción para introducir la concentración deseada y elegir una base de nicotina. Al mezclar más adelante con las existencias de premezcla, la calculadora tendrá en cuenta la composición del lote preparado.

<a name="production"></a>

## Guardar, preparar & usar existencias

Con la gestión de envases, las cantidades se toman de los envases con contenido en su orden guardado. Cada preparación nueva recibe un envase de salida nuevo. Si faltan existencias, corrige las cantidades o las existencias antes de preparar.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/save.png" width="20" height="20" alt=""> **Guardar receta**

El icono de guardar registra la receta actual. Si una opción de preparación está activa, esa elaboración forma parte del mismo guardado. Revisa los interruptores antes de guardar.

**Preparar líquido & Preparar premezcla**

En el modo premezcla, activa « Preparar premezcla » antes de guardar. Se descuentan los ingredientes utilizados y se añade el concentrado a las existencias. En el modo receta también puedes guardar la fórmula sin preparar un lote.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/steep-days.png" width="20" height="20" alt=""> **Iniciar maceración**

Con la gestión automática de existencias desactivada, puedes registrar un líquido y su tiempo de maceración en la calculadora sin descontar ingredientes. El precio mostrado es entonces solo una estimación. Si vuelves a preparar el líquido desde la lista de recetas, VapiCore guarda los costes conocidos de los ingredientes elegidos incluso sin descontarlos de las existencias. Este interruptor se desactiva en modo premezcla.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/ingredient-inventory.png" width="20" height="20" alt=""> **Mezclar con existencias**

Sin gestión automática de existencias, este interruptor activa expresamente su consumo. La aplicación comprueba las cantidades disponibles y descuenta los ingredientes utilizados. No es una simple etiqueta.

<a name="output-location"></a>

## Preparar una ubicación

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/context-storage.png" width="20" height="20" alt=""> **Contenedor**

Con la gestión de envases de recetas activada, puedes elegir un contenedor antes de preparar el líquido. En la lista verás el código y el nombre de cada contenedor. Al elegir uno, su color y su código aparecen junto al nombre de la receta.

**Posición**

Después de elegir un contenedor, añade una posición breve si lo necesitas. Ambos datos pertenecen a la preparación futura. Guardar solo la receta no los incorpora a la fórmula ni crea un envase.

<a name="notes"></a>

## Notas de receta & formato

La vista previa muestra el formato de texto compatible. No ejecuta ni carga programas incrustados, imágenes externas o contenido web activo. Por eso una web completa no es adecuada como nota de receta.

**Nota de receta**

Haz clic en cualquier espacio libre del campo de notas para escribir. También puedes pegar y editar texto. La nota se guarda con la receta.

**Botón de formato**

El pequeño botón superior derecho abre o cierra la barra de herramientas. Selecciona el texto antes de cambiar su formato o sus mayúsculas y minúsculas. La barra se superpone sin mover el texto.

**Negrita, cursiva & subrayado**

Estos botones dan formato al texto seleccionado. Puedes combinar formatos. Durante la edición normal, usa el atajo habitual de deshacer para revertir la última modificación.

**Pequeño, normal, grande & mayúsculas**

Los tres tamaños cambian el tamaño de letra de la selección. Los botones de mayúsculas y minúsculas cambian las propias letras. Normal restablece el tamaño sin borrar el texto.

**Lista & quitar formato**

Lista convierte el texto correspondiente en una lista con viñetas. Quitar formato elimina el formato de los caracteres seleccionados y conserva el texto.

**Editor HTML**

HTML abre el panel derecho con el código arriba y una vista previa del mismo tamaño debajo. Los cambios aparecen inmediatamente en la vista previa y pasan al borrador de la nota. Cerrar el panel no los descarta. Guarda después la receta para conservarlos.

<a name="rounding"></a>

## g, mg & visualización redondeada

En Ajustes, Valores predeterminados, Precisión de cálculo, elige g o mg y cálculo exacto, redondeo hacia arriba o hacia abajo. El cálculo exacto muestra pesos con hasta tres decimales en g o mg enteros. Los mililitros muestran hasta dos decimales.

El redondeo utiliza pasos de 0,1 g o 100 mg y de 0,1 ml. Por ejemplo, 43,888 g se redondea hacia arriba a 43,90 g y hacia abajo a 43,80 g. En mg son 43.900 mg y 43.800 mg.

El redondeo solo cambia la visualización. Los cálculos, las preparaciones guardadas y los descuentos de existencias siguen utilizando las cantidades calculadas. Los totales también se basan en valores sin redondear. Dosificar cantidades redondeadas puede producir pequeñas diferencias con las existencias registradas.

<a name="reset-validation"></a>

## Restablecer & completar los datos

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/reset.png" width="20" height="20" alt=""> **Restablecer lista**

Tras confirmar, Restablecer inicia una receta vacía con los valores predeterminados actuales. No elimina las recetas ni los ingredientes guardados.

**Falta el nombre de la receta**

Guardar sin nombre resalta el campo. Al continuar en otro campo desaparece ese resaltado temporal. Sigue siendo necesario introducir un nombre para guardar correctamente.

**Objetivo imposible o ingrediente ausente**

Comprueba concentración objetivo, proporción del soporte, suma de porcentajes e ingredientes seleccionados. Un porcentaje mostrado no sustituye la selección del ingrediente. Si algún ingrediente ha cambiado, recarga los datos y revisa el cálculo antes de preparar.

## Capítulos relacionados

- [Gestionar ingredientes](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/ES-Gestionar-ingredientes)
- [Calculador de bases](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/ES-Calculador-de-bases)
- [Interfaz & tablas](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/ES-Interfaz-tablas)
- [Conceptos básicos](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/ES-Conceptos-basicos)

[Deutsch](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/DE-Rechner) · [English](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/EN-Calculator) · [Français](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/FR-Calculateur) · [Español](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/ES-Calculador)
