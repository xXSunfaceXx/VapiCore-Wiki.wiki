# <img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/navigation/Rechner.png" width="28" height="28" alt=""> Calculator

[Manual](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/User-Manual) › Ingredients & mixing

Use the calculator to develop a recipe, calculate quantities and decide whether saving records only the formula or also a preparation.

<a name="start"></a>

## Calculating a recipe

1. Enter the target volume in ml and the desired nicotine strength. Set the PG/VG target using the percentage fields in the PG and VG rows.
2. Choose the required bases from your ingredient list. Add flavor rows with plus, select a flavor for each and enter its percentage.
3. Check the totals row and any footer messages. Give the recipe a name and optionally add a rating, steep days, categories, tags and notes.
4. Leave production options off to save only the formula. Enable the appropriate option to record a preparation, then click the save icon.

<a name="targets"></a>

## Target mix & carrier ratio

**Amount (ml)**

The target volume is the desired total volume of finished liquid. Changing it scales ingredient quantities without changing flavor percentages. In premix mode it still refers to the eventual finished liquid volume.

**Nicotine (mg/ml)**

Enter the strength you want for the finished liquid. If the selected nicotine base is too weak or would add too much PG or VG for your target mix, the calculator marks it in red and shows 0 ml for that base. The footer prompts you to choose a suitable base. With “Only from nicotine”, this field is locked and the mix determines the final strength.

**PG & VG percentage fields**

These fields set the target ratio of the whole liquid. They are not the individual amounts of pure PG and VG to add. The calculator accounts for carrier already present in flavors and nicotine bases and calculates only the remaining amount.

<a name="recipe-data"></a>

## Name & recipe information

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/recipe-name.png" width="20" height="20" alt=""> **Recipe name**

A name is required to save. Keeping the name of an opened recipe edits that entry. A new name saves a new recipe. To rename an entry only, use the corresponding list action.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/search.png" width="20" height="20" alt=""> **Magnifier in the recipe name**

The magnifier opens your searchable recipe list. Select a recipe to load it into the calculator. Replacing an edited draft may require confirmation. After loading, check that every required ingredient is selected.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/star-full.png" width="20" height="20" alt=""> **Rating**

The stars rate the recipe, not its individual flavors. Whole and half stars are available. Recipe ratings can also filter later analysis in the flavor map.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/steep-days.png" width="20" height="20" alt=""> **Steep days**

This value belongs to the recipe and supplies the steep time when recording a preparation. Entering days alone creates neither liquid nor stock consumption.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/tags.png" width="20" height="20" alt=""> **Tags & flavor categories**

Separate tags with commas. Select multiple categories in the category menu. These assignments belong to the recipe and are not automatically copied to its ingredients.

<a name="ingredient-rows"></a>

## Choosing ingredients & percentages

**Ingredient field**

Click a row’s ingredient field. Search for an ingredient and optionally filter by type and manufacturer. The list contains your own ingredients. The selected entry shows manufacturer, name and available stock. For nicotine bases, the picker also shows the strength of the base in mg/ml.

**Type**

The type follows the chosen ingredient. Fixed base rows require their matching type. In an added row, choose an allowed ingredient such as a flavor or another base.

**% for an added ingredient**

Enter this ingredient’s share of the target mix. At 100 ml, 2% equals 2 ml. Clearing a percentage sets it to 0. Changing a recipe percentage does not change the ingredient’s personal single, recommended or maximum values. The calculator highlights missing ingredients and leaves them out of the preview. Total volume, weight and percentages reflect the remaining ingredients. If the nicotine base is missing, the total shows the strength achieved without it. Check the values again after selecting a replacement.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/add.png" width="20" height="20" alt=""> **Plus & X**

Plus adds a new row. The small X removes only that draft row, not the ingredient from your ingredient list. Fixed base rows remain according to the selected mixing mode.

<a name="columns"></a>

## Reading the calculated columns

**Flavor**

This column shows each row’s flavor contribution to the whole target mix. PG, VG, VPG and nicotine base have no flavor contribution in this calculation and show a placeholder.

**mg/ml**

The row value is its contribution to the target mix’s nicotine strength. It is not the selected base’s bottle strength. The total shows the achieved strength.

**PG % & VG %**

The calculated columns show each ingredient’s contribution to the overall PG/VG ratio. They include PG or VG already supplied by flavors or nicotine bases.

**ml & g or mg**

ml is the calculated volume for that row. Weight comes from that volume and the selected ingredient’s density. Choose the global g or mg unit and display rounding under Defaults.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/price.png" width="20" height="20" alt=""> **Totals & cost**

The totals row summarizes volume, weight, flavor, nicotine and carrier percentages. Cost uses saved ingredient prices. A leading ≥ means only known costs are included. Without enough price information, no price can be displayed.

<a name="special-modes"></a>

## Special mixing modes

Only from nicotine and Only with VPG base are mutually exclusive. Neither is available in premix mode. Check any conflicting extra rows and remove them if necessary before saving.

**Only from nicotine**

This mode uses flavors and nicotine base without additional pure PG, VG or VPG. The base fills the remaining target volume. Nicotine strength and carrier ratio result from that mixture. VPG mode is disabled while it is active.

**Only with VPG base**

The selected VPG base fills the remaining target volume. The actual PG/VG ratio follows from all ingredients. Turning this mode off removes its dedicated VPG selection. A VPG ingredient deliberately added as an ordinary extra row is separate.

<a name="premix"></a>

## Calculating a premix

A premix formula and prepared premix stock are different things. Make premix records concentrate stock. A premix does not start its own liquid steep timer. Finished liquid is created when you later mix from that premix.

**Premix mode**

Premix mode calculates concentrate for the specified eventual liquid volume. It does not top up with PG and VG to the finished volume. At a target of 100 ml and 10% total flavor, the flavors therefore produce 10 ml of concentrate.

**Allow nicotine**

A premix without nicotine contains only flavours. The nicotine field in the target mix is greyed out. Enable “Allow nicotine” to enter the target strength and choose a nicotine base. When you mix from premix stock later, the calculator uses the composition of the batch you made.

<a name="production"></a>

## Saving, preparing & using stock

With package management enabled, required ingredient quantities are taken from nonempty packages in their saved order. A new preparation receives a new output package. If stock is insufficient, correct the quantities or stock before preparing.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/save.png" width="20" height="20" alt=""> **Save recipe**

The save icon stores the current recipe. If a production option is active, the corresponding preparation is part of that save. Check these switches before saving.

**Make liquid & Make premix**

In premix mode, turn on “Make premix” before saving. The ingredients used are deducted and the concentrate is added to stock. In recipe mode you can also save the formula without making a batch.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/steep-days.png" width="20" height="20" alt=""> **Start steep timer**

With stock automation off, you can record a liquid and its steep time in the calculator without deducting ingredients. The price shown is then a preview only. When you remix from the recipe list, VapiCore saves the known costs of the selected ingredients even without a stock deduction. This switch is disabled in premix mode.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/ingredient-inventory.png" width="20" height="20" alt=""> **Mix from stock**

Without stock automation, this switch explicitly enables stock consumption. The app still checks available quantities and deducts the ingredients used. It is not merely a label.

<a name="output-location"></a>

## Preparing a storage location

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/context-storage.png" width="20" height="20" alt=""> **Storage container**

With recipe package management enabled, you can choose a storage container before making the liquid. The list shows each container’s code and name. Once you choose one, its colour and code appear beside the recipe name.

**Position**

After selecting a container, add a short position if needed. Container and position belong to the future output. Saving only the recipe does not store them in the formula or create a package.

<a name="notes"></a>

## Recipe notes & formatting

The preview shows supported text formatting. Embedded programs, external images and active web content are not run or loaded. A complete website is therefore not suitable as a recipe note.

**Recipe note**

Click any empty area of the note field to start typing. You can also paste and edit text. The note is saved with the recipe.

**Formatting button**

The small button at the top right of the note opens or closes the toolbar. Select text before changing its formatting or case. The toolbar overlays the note without moving the text.

**Bold, italic & underline**

These buttons format the current text selection. You can combine formats. During normal text editing, use the usual undo shortcut to undo the last edit.

**Small, normal, large & letter case**

The three sizes change the selection’s font size. Separate uppercase and lowercase buttons change the letters themselves. Normal resets font size without deleting text.

**List & clear formatting**

List arranges the relevant text as a bulleted list. Clear formatting removes character formatting from the selection while keeping the text.

**HTML editor**

HTML opens the right side panel with HTML source above an equally sized preview. Code changes immediately appear in the preview and become part of the current note draft. Closing the panel does not discard them. Save the recipe afterward to keep them permanently.

<a name="rounding"></a>

## g, mg & rounded display

Under Settings, Defaults, Calculation accuracy, choose g or mg and exact calculation, rounding up or rounding down. Exact calculation displays weights with up to three decimal places in g or as whole mg. Milliliters show up to two decimal places.

Rounding uses steps of 0.1 g or 100 mg, and 0.1 ml. For example, 43.888 g rounds up to 43.90 g and down to 43.80 g. In mg, these values are 43,900 mg and 43,800 mg.

Rounding changes only the display. Calculations, saved preparations and stock deductions still use calculated quantities. Totals are also based on unrounded values. Dosing rounded amounts can therefore create small differences from the recorded stock.

<a name="reset-validation"></a>

## Resetting & incomplete inputs

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/reset.png" width="20" height="20" alt=""> **Reset list**

After confirmation, Reset starts a blank recipe using your current defaults. It does not delete saved recipes or ingredients.

**Missing recipe name**

Saving without a name highlights the field. Continuing in another field removes this temporary highlight. A name is still required before saving can succeed.

**Unreachable target or missing ingredient**

Check target strength, carrier ratio, total percentages and the ingredients explicitly selected. A displayed percentage does not replace selecting an ingredient. If an ingredient has changed meanwhile, reload the data and review the calculation before preparing.

## Related chapters

- [Managing ingredients](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/EN-Managing-ingredients)
- [Base calculator](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/EN-Base-calculator)
- [Interface & tables](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/EN-Interface-tables)
- [Basics](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/EN-Basics)

[Deutsch](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/DE-Rechner) · [English](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/EN-Calculator) · [Français](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/FR-Calculateur) · [Español](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/ES-Calculador)
