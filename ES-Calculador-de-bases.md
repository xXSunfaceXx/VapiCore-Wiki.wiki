# <img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/navigation/Basenrechner.png" width="28" height="28" alt=""> Calculador de bases

[Manual](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Manual-de-usuario) › Ingredientes & mezclas

El calculador de bases mezcla PG, VG, VPG y bases de nicotina para obtener un ingrediente base. Puedes fijar un objetivo o introducir cantidades libres. No crea recetas, premezclas ni líquidos terminados.

<a name="workflow"></a>

## Calcular & guardar una base

1. Introduce un nombre de base y un fabricante. Las categorías y etiquetas son opcionales. Puedes ver el cálculo antes de completar estos campos obligatorios.
2. Decide si quieres utilizar existencias. Con Usar existencias seleccionas ingredientes reales. Sin esta opción describes las fuentes directamente con tipo, concentración y PG/VG.
3. Deja Entrada libre desactivada para calcular cantidades según un volumen y composición objetivo. Actívala para definir tú mismo los mililitros de cada fuente.
4. Revisa el resultado y guarda con el icono de guardar. El resultado aparece como ingrediente. Si Usar existencias está activado, las cantidades de origen se consumen en ese momento.

<a name="target"></a>

## Mezcla objetivo

**Cantidad (ml)**

El volumen total deseado de la base final. Con la entrada libre desactivada, determina la cantidad calculada de cada fila de origen.

**Concentración (mg/ml)**

Para una mezcla objetivo sin nicotina, selecciona solo PG, VG o VPG sin nicotina. Si seleccionas una fuente de nicotina, introduce una concentración objetivo superior a 0 mg/ml. En el modo de cantidades libres se calcula a partir de los volúmenes utilizados.

**PG % & VG %**

La proporción del soporte deseada para la base. Cambiar un valor ajusta el otro hasta sumar 100 %. Las fuentes disponibles deben permitir obtener esa proporción.

<a name="identity"></a>

## Nombrar & clasificar el resultado

**Nombre de la base**

Este será el nombre del ingrediente producido. El campo empieza vacío y debes completarlo antes de guardar. Un ingrediente existente con la misma identidad debe corresponder a la nueva composición.

**Fabricante**

Selecciona un fabricante de la lista con búsqueda o introduce una denominación propia. Junto con el nombre de la base identifica el resultado.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/aroma-category.png" width="20" height="20" alt=""> **Categorías**

Las categorías elegidas se asignan al ingrediente producido. Puedes elegir varias. Si el resultado coincide con uno existente, sus categorías se conservan mientras no las cambies expresamente.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/tags.png" width="20" height="20" alt=""> **Etiquetas**

Separa varias etiquetas con comas. Pertenecen al ingrediente resultante. Un ingrediente existente coincidente conserva sus etiquetas si no las cambias expresamente. Vaciar el campo intencionadamente las elimina.

<a name="switches"></a>

## Combinar existencias & entrada libre

Sin Usar existencias no se descuentan ingredientes existentes. Define tú mismo la composición de las fuentes en la tabla. Aun así puedes guardar el resultado calculado como ingrediente con su cantidad.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/ingredient-inventory.png" width="20" height="20" alt=""> **Usar existencias**

Activa esta opción para utilizar ingredientes de tus existencias, incluso si la gestión automática está desactivada. Selecciona los ingredientes en la tabla. La calculadora utiliza su composición y densidad. Las cantidades utilizadas se descuentan de tus existencias al guardar la mezcla.

**Entrada libre**

Introduce tú mismo los ml de cada fuente. Los campos objetivo quedan desactivados y el resultado calcula volumen total, concentración y PG/VG a partir de tus cantidades. Funciona tanto con Usar existencias como sin esa opción.

<a name="sources"></a>

## Editar las filas de origen

**Tipo & ingrediente**

Sin usar existencias, elige directamente el tipo Nicotina, PG, VG o VPG. Con existencias, el campo de ingrediente abre la búsqueda con filtros de tipo y fabricante. El calculador de bases no utiliza aromas.

**mg/ml, PG % & VG %**

Estos valores describen cada fuente, no el resultado. Puedes editar directamente las fuentes descritas libremente. PG y VG puros tienen proporciones fijas. Los ingredientes seleccionados de existencias muestran sus valores guardados sin edición libre.

**ml**

Con Entrada libre introduces aquí la cantidad de cada fuente. En caso contrario, la columna muestra la cantidad calculada para la mezcla objetivo y no se puede editar directamente. Al menos una fuente debe aportar una cantidad positiva.

**g o mg**

El peso se calcula con la cantidad y densidad. Los ingredientes de existencias usan su densidad guardada, mientras las fuentes libres usan un cálculo con las densidades predeterminadas y la composición. La unidad y el redondeo siguen los ajustes de precisión.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/add.png" width="20" height="20" alt=""> **Añadir fuente & X**

Más añade una fila de origen, hasta doce fuentes. La X elimina una fila. Siempre queda al menos una. Eliminar una fila no borra un ingrediente.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/original/overview.png" width="20" height="20" alt=""> **Altura de filas & columnas**

Estas herramientas ajustan la presentación de la tabla. El menú de columnas controla qué columnas se muestran y su orden. Los cambios de visualización no modifican las cantidades.

<a name="result"></a>

## Resultado & guardado

Al mezclar desde existencias, se tienen en cuenta los costes conocidos de las fuentes consumidas. Sin precios de origen no se puede calcular un coste completo. Guardar una base no es preparar una receta.

Si el mismo fabricante ya tiene un ingrediente con ese nombre y otra composición, elige otro nombre de base. El resultado tampoco puede ser una fuente consumida. Si el objetivo no es posible, revisa fuentes, concentración y PG/VG o cambia a entrada libre.

**Resultado & base total**

El resultado indica volumen total, concentración de nicotina obtenida y proporción PG/VG. La fila de totales añade el peso total. Revisa estos valores independientemente del redondeo de visualización.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/save.png" width="20" height="20" alt=""> **Guardar como ingrediente**

El icono de guardar crea la base final como ingrediente o añade existencias a un ingrediente existente que coincida de forma única. Nombre, fabricante y composición deben corresponder. Con la gestión de envases se crea un envase de salida.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/reset.png" width="20" height="20" alt=""> **Restablecer**

Restablecer pide confirmación en la barra inferior. Al confirmar se descartan todos los datos del calculador de bases y se aplican los valores predeterminados actuales. Los ingredientes y movimientos de existencias ya guardados se conservan.

## Capítulos relacionados

- [Gestionar ingredientes](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/ES-Gestionar-ingredientes)
- [Calculador](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/ES-Calculador)
- [Conceptos básicos](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/ES-Conceptos-basicos)

[Deutsch](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/DE-Basenrechner) · [English](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/EN-Base-calculator) · [Français](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/FR-Calculateur-de-base) · [Español](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/ES-Calculador-de-bases)
