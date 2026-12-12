# <img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/import.png" width="28" height="28" alt=""> Import, export & templates

[Manual](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/User-Manual) › Data & help

Transfer supported flavour lists and recipe formulas, or use your own CSV following the template. Always review the preview before applying data.

<a name="sources"></a>

## Choose an import source

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/import.png" width="20" height="20" alt=""> **Import**

Use the import button in Ingredients or Recipes. Select a source in the drawer. Import creates saved entries, not a batch of liquid.

**File / template & Choose file**

For ATF flavour lists and recipes in JSON/CSV, supported ELR/VCC files, VapiCore recipes and completed CSV templates. Format detection is automatic. If several formats match, choose the correct one.

**Folder of recipe files**

Choose a folder of supported recipe files for batch import. Review the summary and start importing. The footer shows progress. Folder import does not replace individual import of your own CSV template.

**ATF recipe links**

Paste one public ATF recipe link per numbered line. Scroll sideways to read a long link, then click Import. Internet must be enabled. Then review the flavours and choose whether to add them to ingredients or shopping.

**ELR text & Paste**

Paste recipe text supplied by ELR, such as Markdown, BBCode, HTML or plain text. Paste reads the clipboard when clicked. Load the preview and check flavours and percentages.

**QR image**

Under Import, choose QR image and select the saved card. An ingredient card opens an ingredient preview. A recipe card opens a recipe preview. Check the details and confirm the import.

<a name="preview"></a>

## Review & apply the preview

**Read, New, Existing, Duplicates & Invalid**

These counts distinguish parsed records from genuinely new entries. Owned ingredients are not duplicated and their stock is not added again. Table filters may still hide existing entries.

**Recipe names & name clashes**

Recipes with the same name, flavours and percentages are skipped. Your notes and steeping time are kept. If a different recipe uses the same name, change the name in the highlighted row or deselect it. Folder import renames such variants automatically.

**Select missing flavours**

The list shows flavours from the selected recipes that are missing from your ingredients. A flavour in your ingredients still counts as owned at 0 ml. It stays in the imported recipe.

**Import to ingredients & add to shopping**

New recipe imports add the selected missing flavours to your ingredients by default. Turn this option off to save only the recipe. You can also choose independently whether to add the flavours to your shopping list.

**Exclude stock**

If a provider import requests stock confirmation because bottle management is active, you can import flavours without external stock amounts. Your own CSV template has a separate initial-bottle workflow.

**Apply, cancel & retry**

Apply saves the reviewed selection. Previewing alone changes nothing. Completed files remain imported if batch import is cancelled. Read the result and check remaining files before retrying.

<a name="templates"></a>

## Prepare your own tables

Save the intended sheet as UTF-8 CSV. Choose the correct separator in your spreadsheet program, not spaces. A heading such as Price/ml must remain in one cell. ODS, XLSX, arbitrary text lists and calculated spreadsheet blocks are not imported directly as templates.

1. Use one row per ingredient. Manufacturer and flavour name are required. Leave unknown optional values empty and remove totals or extra heading rows from the data.
2. Save as CSV. Open Ingredients or Recipes, then Import, File / template and Choose file.
3. Check counts, ignored columns, storage containers and any initial bottles. Correct errors in the file before applying the import.

**Template & template language**

Open Import templates in Settings. Choose Ingredients or Recipes and a language. The explanation shows the exact downloaded CSV headings. All four template languages work regardless of the app language.

**Download CSV template & Explanation**

Download and fill the empty template header, or rename existing columns exactly as shown. Each heading belongs in one cell. Open Explanation for the complete import route.

<a name="ingredient-columns"></a>

## All ingredient template columns

Single%, Recommended% and Max% are your personal dosages. Rename a generic percentage column only if it really has that meaning. Density, flavour categories and ATF statistics are not current template columns.

**Manufacturer**

Manufacturer abbreviation or full manufacturer name.

**Flavor name**

Name of the flavor or base. Use the official flavor name for ATF matching.

**Type**

Flavor, PG, VG, VPG or Nicotine. Empty means Flavor.

**Stock/ml**

Your total available stock in ml, for example 10 or 10 ml. Leave blank if unknown.

**Container**

Container name, up to 24 characters. Assignments and new containers are shown before import.

**Position**

Position in the container, up to 6 letters, digits or hyphens. Without a position, only the container is assigned.

**Stock-alert/ml**

Stock level in ml at which the app marks low stock.

**Note**

Your personal note about the ingredient.

**Single%**

Your dosage in % when using this flavor on its own.

**Max%**

Your personal maximum dosage for this flavor in %.

**Recommended%**

Your recommended dosage for this flavor in mixes, in %.

**Stars**

Your rating from 0 to 5. Half stars are allowed, for example 4.5.

**Steeping days**

Your steeping time in whole days, for example 7.

**Price/ml**

Price for 1 ml. Example: 3.50 for 10 ml gives 0.35. Enter without a currency symbol.

**Purchase date**

Purchase date in DD.MM.YYYY format, for example 23.11.2026.

**Retailer**

Name of the retailer where you bought the ingredient.

**Shop URL**

Web address of the retailer’s product page.

**Tags**

Separate tags with commas.

**PG**

PG percentage of the ingredient. For VPG and nicotine, specify at least PG or VG.

**VG**

VG percentage of the ingredient. PG and VG total 100. A missing share is filled in.

**Nicotine**

Nicotine strength in mg/ml, for example 20. Fill in only for the Nicotine type.

<a name="template-storage"></a>

## Storage & ATF matching on import

**Storage assignments in preview**

Existing unique container names are matched. Unknown names appear as Create new and are created only on Apply. Check spelling. A position requires a container, but a container does not require a position.

**Initial bottle**

With ingredient bottle management active, positive template stock creates one bottle per new ingredient with the total volume and location. It does not infer real bottle sizes. A location requires positive stock in this case.

**Unambiguous ATF matches**

Manufacturer abbreviation and correct ATF flavour name enable matching. A unique match adds the ATF link. Without a match, the ingredient remains with your manufacturer. Similar spellings are not automatically treated as the same flavour.

<a name="recipe-template"></a>

## Fill a recipe template

Each row describes one recipe flavour. Place the recipe name and shared details at the start of its group. The optional recipe key distinguishes different recipes with the same name. Percentages refer to finished liquid and are not rescaled to 100% flavour. Leave calculated grams, millilitres, PG, VG and nicotine out of this template.

**Recipe name**

Name of the recipe.

**Manufacturer**

Manufacturer abbreviation or full manufacturer name.

**Flavor name**

Name of the flavour. Use its official flavour name for ATF matching.

**Share**

Flavor percentage in the finished liquid.

**Steeping days**

Your steeping time in whole days, for example 7.

**Note**

Your recipe note. Shared recipe details can be placed in the first row of the recipe group.

**Recipe key**

For recipes with the same name. Use the same key for every row of one recipe.

<a name="export"></a>

## Export flavour lists & recipes

Exporting neither publishes to ATF nor signs you in. For a full backup including ingredients, prices, storage, stocks and settings, use a database backup. Premixes and finished liquids are not interchangeable recipe formulas.

To copy a QR image directly, open the context menu on a single selected row or any unselected row. To copy one of several selected rows, clear the multiple selection first. When pasted as a file, the card has the same name as the exported PNG.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/export.png" width="20" height="20" alt=""> **All or selected**

For ATF files, you can export all entries or just the selected rows.

**ATF JSON, CSV or JSON + CSV**

Choose the exchange format. JSON + CSV writes both files. ATF flavour lists can include only suitably matched flavours. Check the notice about omitted entries.

**Stock, costs & notes in flavour exports**

These three optional details are initially off. Enable only the personal information you want to share. A flavour list export is not a complete database backup.

**VapiCore JSON for one recipe**

Shares the flavour formula with recipe details and notes. Personal target volume, nicotine strength, PG/VG target, stocks and bottles are not included as a production order.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/context-qr-export.png" width="20" height="20" alt=""> **Generate, copy & save QR**

Choose the QR format in the export dialog and select one recipe row. To share a recipe directly, use the QR clipboard action in its context menu, then paste the card as an image. Below the code, the card shows the recipe name and a numbered list of flavours with their manufacturers and percentages. The total flavour percentage appears below the list. Click the card to copy it. A green check mark and “Copied” appear where you clicked. You can also save the card as a PNG to share. QR exports omit recipe notes. If a recipe is too large to fit in one code, use file export.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/context-qr-export.png" width="20" height="20" alt=""> **Share one ingredient as a QR image**

Use the QR clipboard action in the ingredient’s context menu to copy its name, manufacturer, type and composition as an image. To include stock or the ATF URL, open Export, choose the QR format and turn on the fields you want. Click the preview to copy the card, or save it as a PNG.

## Related chapters

- [Recipes](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/EN-Recipes)
- [Shopping list & purchases](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/EN-Shopping-list-purchases)
- [Storage manager](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/EN-Storage-manager)
- [Bottles & consumption order](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/EN-Bottles-consumption-order)
- [ATF catalogue & flavour statistics](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/EN-ATF-catalogue-flavour-statistics)

[Deutsch](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/DE-Import-Export-Vorlagen) · [English](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/EN-Import-export-templates) · [Français](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/FR-Import-export-modeles) · [Español](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/ES-Importacion-exportacion-plantillas)
