# <img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/navigation/Zutaten.png" width="28" height="28" alt=""> Managing ingredients

[Manual](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/User-Manual) › Ingredients & mixing

The ingredient list is your personal stash. Maintain the product data used to calculate volumes, weights, costs and stock consumption here. By default, only PG/VG, density and ATF URL are hidden. Use the column menu to choose and reorder columns. Your existing settings are preserved.

<a name="add"></a>

## Adding or importing an ingredient

1. Use the plus button to open a new ingredient. Alternatively, use Import to load a supported file. Catalog flavors can also be added to your ingredients through the shopping list.
2. Enter the name and manufacturer and choose the correct type. Check the composition and add details such as price, stock and a note.
3. Save the ingredient. Details shows its information without editing. Use Edit in the context menu to change it later. After adding an ingredient, the form clears for the next one.

<a name="identity"></a>

## Name, manufacturer & organization

**Name & manufacturer**

Both fields identify the ingredient. Select a manufacturer from the searchable list or enter your own. A unique ATF match requires a manufacturer and flavor name that correspond to the catalog.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/star-full.png" width="20" height="20" alt=""> **Rating**

Rate the ingredient using whole or half stars. No stars means unrated. This rating belongs to the ingredient and does not change ratings of recipes containing it.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/aroma-category.png" width="20" height="20" alt=""> **Flavor categories**

Choose one or more categories using the switches. Icons and names help organize and filter your ingredients. Manage your own categories in the categories area.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/tags.png" width="20" height="20" alt=""> **Tags**

Separate multiple free-form tags with commas. Tags supplement categories, for example with a product series or a personal organizing term.

<a name="types"></a>

## Choosing the correct type

**Flavor**

For flavor products. This type has personal dosage and steep-time fields and may have ATF statistics. New flavors start with PG as their carrier, which you can adjust when needed.

**Nicotine**

For a nicotine base with its actual strength in mg/ml and its PG/VG ratio. The type name does not mean the ingredient contains pure nicotine.

**PG, VG & VPG**

PG stands for pure propylene glycol and VG for pure vegetable glycerin. VPG is a premixed nicotine-free base whose PG/VG ratio you enter. These types do not count as flavor.

<a name="composition"></a>

## Composition & weight

**PG % & VG %**

Enter the product’s carrier ratio. Changing one percentage adjusts the other to total 100%. Pure PG and VG types have a fixed ratio.

**Nicotine (mg/ml)**

This field appears for the Nicotine type. It describes the strength of the purchased or created base, not the desired strength of the eventual liquid.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/density-rho.png" width="20" height="20" alt=""> **Density (g/ml)**

Density tells you how much one millilitre of the ingredient weighs. VapiCore fills in the default when you add an ingredient and recalculates the density when you change its type, PG/VG ratio or nicotine strength. If you know the density of your product, you can enter it here.

<a name="dosage"></a>

## Personal values & ATF statistics

The curves show how often an ingredient is used at each percentage. “My curves” uses your saved recipes and “ATF curves” uses recipe data from ATF. Your personal dosage settings are separate.

**Single %**

Your own percentage for using the flavor on its own. This is a personal reference, not automatically the flavor’s percentage in every recipe.

**Recommended % & Max %**

Record your own recommended percentage and maximum here. Recipe edits and ATF updates do not replace these personal values with recipe percentages.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/steep-days.png" width="20" height="20" alt=""> **Steep days from & to**

The first field records a steep time. The second adds an upper value for a range. This ingredient reference does not start a timer and is separate from a prepared liquid’s steep time.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/context-atf.png" width="20" height="20" alt=""> **ATF values & Ingredient statistics**

A unique catalogue match may already provide values for the ATF columns. Right-click the ingredient and choose Ingredient statistics. “My curves” shows your dosages even offline. If the ingredient is linked to ATF, you can refresh the statistics under “ATF curves”.

<a name="stock"></a>

## Stock, alerts & storage

**Stock (ml)**

When adding an ingredient, enter how many ml you have. If bottle management is on and the amount is greater than zero, saving creates the first bottle with that amount. Use bottle management to add further bottles. With it turned off, you can edit the total stock in the ingredient form later.

**Stock alert (ml)**

This threshold marks low stock. Table highlighting also depends on the enabled stock alert color in Settings. The alert does not automatically order an ingredient.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/context-storage.png" width="20" height="20" alt=""> **Storage container & position**

Choose a container from Storage Manager when adding the ingredient. You can then enter a position such as A3. With bottle management on, the first bottle uses that location. If you enter 0 ml, VapiCore remembers it for your first bottle.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/context-packages.png" width="20" height="20" alt=""> **Package management**

Open it from the context menu to add, edit or order individual quantities. Consumption follows the order from top to bottom. The first nonempty package automatically displays a green dot and Open. There is no separate opening switch.

<a name="prices"></a>

## Purchases & pricing

Calculator costs use the required milliliters and the saved price per ml. A missing price can make the cost display incomplete. Having stock alone does not provide a purchase price.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/price.png" width="20" height="20" alt=""> **Cost & volume**

Enter the purchase cost and the volume bought in ml. Price/ml is calculated from these values and updates as you type. For example, 6 for 30 ml gives 0.20 per ml.

**Purchase date & retailer**

These optional fields describe your purchase. The retailer is separate from the ingredient’s manufacturer. They do not change the ingredient’s composition.

<a name="notes-links"></a>

## Notes & links

**Note**

Save free text about the product here, such as personal impressions or sourcing details. Ingredient notes are plain text. The recipe note formatting editor is a separate field.

**ATF URL**

This link identifies the ATF flavor page for retrieving statistics. A manually added ingredient can also be linked this way. Use the matching flavor’s link, not a recipe link.

**Shop URL**

The shop link points to a purchasing source. It is not used for ATF matching and is saved separately from the ATF URL.

<a name="actions"></a>

## Filters & context actions

Search and type, manufacturer, rating, category and storage filters narrow your ingredient list. Combine them to find, for example, one manufacturer’s flavors in a certain box. Filtering changes neither stock nor assignments.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/context-edit.png" width="20" height="20" alt=""> **Bulk editing**

Select several ingredients and choose Set storage location from the context menu. With bottle management on, all their bottles move to the chosen container and keep their positions. If an ingredient has no bottles yet, this container is suggested when you add one. Choosing no container also clears the positions. You can also change ratings, categories and prices together. With bottle management off, you can adjust stock directly.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/context-shopping.png" width="20" height="20" alt=""> **Add to shopping list**

Add the selected ingredients as shopping reminders. This does not create stock. Use the shopping list to plan or record the purchase later.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/context-aroma-map.png" width="20" height="20" alt=""> **Open in flavor map**

When the flavor map is enabled, inspect a flavor and its recipe connections directly. The map analyzes your saved recipes.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/import.png" width="20" height="20" alt=""> **Import & export**

Table tools open the relevant exchange dialog. A selection limits export to those items. Review the format and scope in the export dialog. Supported import files first appear as a preview.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/context-remove.png" width="20" height="20" alt=""> **Delete & clear selection**

Delete removes the affected list entries after confirmation. Clear selection only removes the selection marks. Previously saved preparations remain separate records.

## Related chapters

- [Basics](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/EN-Basics)
- [Interface & tables](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/EN-Interface-tables)
- [Calculator](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/EN-Calculator)
- [Base calculator](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/EN-Base-calculator)

[Deutsch](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/DE-Zutaten-verwalten) · [English](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/EN-Managing-ingredients) · [Français](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/FR-Gerer-les-ingredients) · [Español](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/ES-Gestionar-ingredientes)
