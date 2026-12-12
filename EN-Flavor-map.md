# <img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/navigation/Aromakarte.png" width="28" height="28" alt=""> Flavor map

[Manual](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/User-Manual) › Explore your data

Explore which flavours occur together in your saved recipes. The map analyses recipe relationships, not purchased quantities or ATF recipes you have not imported.

<a name="start"></a>

## Load a view

**Enable flavor map**

The feature is initially off. Enable it during setup or later in Inventory & Statistics. Its page then appears in the main menu.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/context-aroma-map.png" width="20" height="20" alt=""> **Search flavors & Open in flavor map**

Choose a flavour using search, type and manufacturer. Alternatively, an ingredient’s context action opens its map directly. The view shows that flavour and matching partners from its recipes. Unrelated flavours stay hidden.

**All**

Analyses all matching saved recipes with the current filters. It does not download new ATF recipes. A very large graph first asks for confirmation in the footer.

**Recipe & flavour counters**

The top counters show recipes and flavours covered by the current selection. Filters and focus can reduce them. Rows on one table page are not the total number of flavours analysed.

<a name="filters"></a>

## Filter shared recipes

**Recipes from**

Minimum number of shared recipes per flavour pair. With one flavour selected, 4 keeps partners sharing at least four recipes. Zero shows all. Multi-digit values apply only when you leave the field or press Enter.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/star-full.png" width="20" height="20" alt=""> **Recipe rating**

Choose a minimum rating. Three stars includes recipes rated three stars or more. With no restriction, unrated recipes count too. Individual flavour ratings are not filtered.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/tags.png" width="20" height="20" alt=""> **Tags**

Filters recipe tags. With several selected tags, a match may contain any one of them. Rating, category and other filters apply at the same time.

**Bases**

Enable PG, VG, VPG and nicotine separately in the dropdown. They start off. Enabled types include matching base ingredients from the analysed recipes.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/aroma-category.png" width="20" height="20" alt=""> **Category & recipe category**

Category opens the category drawer. Recipe categories choose which recipes are analysed. Multiple choices within that list are alternatives.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/aroma-category.png" width="20" height="20" alt=""> **Flavour category**

The second category list limits visible flavours by their own categories. Recipe and flavour categories are different and can work together. An empty selection means no category restriction.

**Partners in other categories**

Below the flavour categories, available only when a flavour category is selected. It includes directly connected flavours in other categories. Other recipe filters still apply.

<a name="combine"></a>

## Explore several flavours together

For a combination, Recipes from counts shared recipes with the entire selection. Example: select A and B and set 3. Partner C appears if at least three matching recipes contain A, B and C. Separate recipes for A with C and B with C are not enough.

**Combination & search**

Opens flavour selection in the drawer. Search by flavour name or manufacturer and enable the desired flavours. The displayed count shows how many you selected.

**Show & remove from selection**

Show includes only recipes containing all selected flavours together. Remove one to loosen the condition. Selected flavours form the centre, surrounded by their shared partners.

<a name="exclude"></a>

## Exclude flavours deliberately

**Exclude flavours & Excluded**

Open the exclusion filter, find a flavour and turn on Excluded. Here an enabled switch means hide. This lets you remove frequent sweeteners from the display without deleting ingredients or recipes.

**Enable all & disable all**

Enable all clears every exclusion. Disable all excludes the available flavours together. Both apply beyond the visible search results. Remove excluded flavours from any combination you are preparing.

<a name="views"></a>

## 2D, 3D & table

**2D**

The initial view arranges coloured dots in a flat circle. Names and manufacturer abbreviations distinguish flavours. Drag to move the map and use the mouse wheel to zoom.

**3D**

Shows the spherical view with coloured symbols. Drag to move and right-drag to rotate. Arrow keys also rotate the focused map. Large views can require considerable memory and processing power.

**Table**

Analyses all matching flavours without a spatial graph. Sort by flavour, manufacturer, recipes or partners where available. Pagination limits visible rows only. With a focus, the recipe column counts recipes shared with the centre.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/reset.png" width="20" height="20" alt=""> **Zoom in, zoom out, fit & reset**

Plus and Minus change map zoom. Fit uses the available space to show the current map. Reset view restores the initial arrangement. These controls do not delete recipes or replace your filters.

**Colours, sizes & counts**

Gradations show usage within the current view. All emphasises connections. With a centre, shared usage with that flavour matters, and with a combination, usage with the entire selection. Frequency is not a quality rating.

<a name="details"></a>

## Inspect recipes behind a connection

For very large collections, start with one flavour or table view. Even 2D needs memory when there are many connections. Large maps may reload when reopened after leaving the page. This does not alter saved recipes or exclusions.

<img src="https://raw.githubusercontent.com/wiki/xXSunfaceXx/VapiCore-Wiki/media/actions/context-info.png" width="20" height="20" alt=""> **Click a flavour or open details**

Opens related recipes and ratings in the drawer. For a connection or partner, recipes relate to the joint selection. Longer recipe lists have pagination.

**Place in the centre & Back**

Place in the centre rebuilds the view around that flavour and its partners. Unneeded flavours from the previous overview are no longer shown. The small back arrow in details returns to the previous selection.

**Add to combination**

With a combination active, you can add another inspected flavour. All selected flavours must then occur in the same recipes. If no matches remain, relax the selection or filters.

## Related chapters

- [Recipes](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/EN-Recipes)
- [Statistics](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/EN-Statistics)
- [ATF catalogue & flavour statistics](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/EN-ATF-catalogue-flavour-statistics)
- [Import, export & templates](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/EN-Import-export-templates)

[Deutsch](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/DE-Aromakarte) · [English](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/EN-Flavor-map) · [Français](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/FR-Carte-des-aromes) · [Español](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/ES-Mapa-de-aromas)
