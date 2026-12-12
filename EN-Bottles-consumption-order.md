# <img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/context-packages.png" width="28" height="28" alt=""> Bottles & consumption order

[Manual](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/User-Manual) › Recipes & stock

A bottle is an individual container of an ingredient, premix or liquid. Its stock is the sum of the remaining quantities in its bottles.

<a name="details"></a>

## View bottles in the details panel

Open Details from the context menu of an ingredient, premix or liquid. With bottle management on, each bottle is listed under its own name. Beside it you can see the colour-coded box abbreviation, the position and the amount left in ml. To make changes, open bottle management from the context menu.

The rows follow the order in which the bottles are used. A green dot in the first column shows which bottle will be used next. Empty bottles are listed with 0 ml. When there are several bottles, total stock includes every bottle, even those on other pages.

<a name="fields"></a>

## Add & edit bottles

Enable the relevant bottle management option in Inventory & Statistics. Ingredients and produced mixtures have separate switches. Then open Bottle management from the item’s context menu.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/add.png" width="20" height="20" alt=""> **Plus & name**

Plus adds a bottle to the end of the list. Its name helps identify it, for example by its label. The name does not determine consumption order.

**Capacity & remaining volume**

Capacity is the bottle size. Remaining volume is the content actually available in ml and cannot exceed capacity.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/context-storage.png" width="20" height="20" alt=""> **Storage container & position**

The container is the storage box. The position is the place inside it, such as A3. The container field shows the colour of the selected box even when the list is closed. In the main tables, the storage column shows the first assigned location in the order the bottles are used. A coloured +2 beside it means two more bottles are in the box of that colour. Hover over the box abbreviation to see the individual locations. For a new ingredient bottle, the app suggests the existing storage box and position. You can change both.

**Automatic saving**

VapiCore saves valid bottle changes automatically, including when you select several ingredients, premixes or liquids. Use the arrows to move between items.

**Previous, next & refresh**

Arrows move between selected ingredients or mixtures in a multiple selection. Refresh reloads saved values. Follow any notice about unsaved bottles.

<a name="order"></a>

## Which bottle is used first?

If one bottle cannot cover a batch, the remaining amount comes from following bottles. Empty bottles remain listed. Making new liquid always creates a new liquid bottle. Editing names or locations does not change the order.

**Number & drag handle**

Drag bottles up or down by the handle. The first nonempty bottle is consumed first. With the handle focused, Alt plus Up or Down and Alt plus Home or End also work.

**Green dot & Open**

Automatically marks the first bottle with remaining stock. Open is not a manual switch. Once empty, the next nonempty bottle becomes active.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/context-remove.png" width="20" height="20" alt=""> **Delete bottle**

The X deletes the chosen bottle after confirmation. Any remaining content is then removed from stock. Check its remaining amount before deleting.

## Related chapters

- [Storage manager](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/EN-Storage-manager)
- [Shopping list & purchases](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/EN-Shopping-list-purchases)
- [Premixes](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/EN-Premixes)
- [Liquids](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/EN-Liquids)

[Deutsch](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/DE-Gebinde-Verbrauchsreihenfolge) · [English](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/EN-Bottles-consumption-order) · [Français](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/FR-Flacons-ordre-de-consommation) · [Español](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/ES-Envases-orden-de-consumo)
