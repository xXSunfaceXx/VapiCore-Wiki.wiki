# <img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/navigation/Basenrechner.png" width="28" height="28" alt=""> Base calculator

[Manual](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/User-Manual) › Ingredients & mixing

The base calculator combines PG, VG, VPG and nicotine bases into a base ingredient. You can set a target or enter free quantities. It does not create recipes, premixes or finished liquids.

<a name="workflow"></a>

## Calculating & saving a base

1. Enter a base name and manufacturer. Categories and tags are optional. You can view the calculation before filling in the required identity fields.
2. Decide whether to use existing stock. With Use stock, select actual ingredients. Without it, describe sources directly by type, strength and PG/VG ratio.
3. Leave Free input off to calculate quantities for a desired target volume and composition. Turn it on to specify the milliliters of each source yourself.
4. Review the result and save using the save icon. The output appears as an ingredient. With Use stock enabled, source quantities are consumed at that point.

<a name="target"></a>

## Target mix

**Amount (ml)**

The desired total volume of the finished base. With free input off, it determines the calculated quantity for each source row.

**Strength (mg/ml)**

For a nicotine-free target, select only nicotine-free PG, VG or VPG. When a nicotine source is selected, enter a target strength above 0 mg/ml. In manual volume mode the strength is calculated from the amounts used.

**PG % & VG %**

The desired carrier ratio of the base. Changing one value adjusts the other to total 100%. Available sources must be capable of producing this ratio.

<a name="identity"></a>

## Naming & organizing the output

**Base name**

This becomes the produced ingredient’s name. The field starts empty and must be completed before saving. An existing ingredient with the same identity must match the new composition.

**Manufacturer**

Select a manufacturer from the searchable list or enter your own label. Together with the base name, it identifies the output.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/aroma-category.png" width="20" height="20" alt=""> **Categories**

Selected categories are assigned to the produced ingredient. Multiple categories are allowed. For a matching existing output, categories remain unchanged unless you explicitly edit them.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/tags.png" width="20" height="20" alt=""> **Tags**

Separate multiple tags with commas. They belong to the output ingredient. A matching existing ingredient keeps its tags unless explicitly changed. Intentionally clearing the input removes them.

<a name="switches"></a>

## Combining stock & free input

Without Use stock, no existing ingredients are deducted. Set source compositions directly in the table. You can still save the calculated output as an ingredient with its quantity.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/ingredient-inventory.png" width="20" height="20" alt=""> **Use stock**

Turn this on to use ingredients from your stock, even when automatic stock tracking is off. Select the ingredients in the table. The calculator uses their saved composition and density. It deducts the quantities used when you save the batch.

**Free input**

Enter the ml quantity of each source yourself. The target fields become disabled while the result calculates total volume, nicotine strength and PG/VG ratio from your quantities. This mode works both with and without Use stock.

<a name="sources"></a>

## Editing source rows

**Type & ingredient**

Without stock use, select Nicotine, PG, VG or VPG directly as the type. With stock use, the ingredient field opens search with type and manufacturer filters. The base calculator does not use flavor ingredients.

**mg/ml, PG % & VG %**

These row values describe the individual source, not the result. Freely described sources can be edited directly. Pure PG and VG have fixed carrier percentages. Selected stock ingredients display their saved values without free editing.

**ml**

With Free input, this is the quantity you enter for each source. Otherwise, the column shows the amount calculated for the target mix and cannot be edited directly. At least one source must produce a positive quantity.

**g or mg**

Weight is calculated from quantity and density. Stock ingredients use their saved product density, while free sources use a calculation from your default densities and composition. Unit and rounding follow the calculation accuracy settings.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/add.png" width="20" height="20" alt=""> **Add source & X**

Plus adds a source row, up to twelve sources. X removes a row. At least one row remains. Removing a row does not delete an ingredient.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/original/overview.png" width="20" height="20" alt=""> **Row height & columns**

These tools adjust the table’s appearance. The columns menu controls visible columns and their order. Display changes do not change source quantities.

<a name="result"></a>

## Result & saving

When mixing from stock, known costs of consumed sources are taken into account for the output. Without maintained source prices, the app cannot derive a complete production cost. Saving a base is not a recipe preparation.

If the same manufacturer already has an ingredient with that name but a different composition, choose another base name. The output also cannot be a consumed source. For an unreachable target, check sources, strength and PG/VG ratio or switch to free input.

**Result & total base**

The result shows total volume, achieved nicotine strength and PG/VG ratio. The totals row adds total weight. Review these values independently of any display rounding.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/save.png" width="20" height="20" alt=""> **Save as ingredient**

The save icon creates the finished base as an ingredient or adds stock to a uniquely matching existing ingredient. Name, manufacturer and composition must match. With package management enabled, an output package is created.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/reset.png" width="20" height="20" alt=""> **Reset**

Reset asks for confirmation in the footer. Confirmation discards all base calculator inputs and applies current defaults. Previously saved ingredients and stock transactions remain.

## Related chapters

- [Managing ingredients](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/EN-Managing-ingredients)
- [Calculator](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/EN-Calculator)
- [Basics](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/EN-Basics)

[Deutsch](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/DE-Basenrechner) · [English](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/EN-Base-calculator) · [Français](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/FR-Calculateur-de-base) · [Español](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/ES-Calculador-de-bases)
