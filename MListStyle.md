## Flow Wiki<br />

### **MListStyle**<br />

* **[MThemeColor](MThemeColor)**<br />
	* **[MColor](MColor)**<br />
		https://www.google.com/design/spec/style/color.html#color-color-palette<br />
		To construct a color, use one of the functions below<br />
		* **color** : [MColorName](MColorName)<br />
		* **shade** : int<br />
		* **accent** : bool<br />

	* **MPrimaryColor**<br />

	* **MPrimaryVariantColor**<br />

	* **MSecondaryColor**<br />

	* **MSecondaryVariantColor**<br />

	* **MBackgroundColor**<br />

	* **MSurfaceColor**<br />

	* **MToolbarColor**<br />

	* **MErrorColor**<br />

	* **MOnPrimaryColor**<br />

	* **MOnSecondaryColor**<br />

	* **MOnBackgroundColor**<br />

	* **MOnSurfaceColor**<br />

	* **MOnToolbarColor**<br />

	* **MOnErrorColor**<br />

	* **MContrastingTextColor**<br />
		* **background** : [MThemeColor](MThemeColor)<br />

	* **MThemedColor**<br />
		* **light** : [MColor](MColor)<br />
		* **dark** : [MColor](MColor)<br />


* **MSelectedColor**<br />
	* **color** : [MThemeColor](MThemeColor)<br />

* **MBackgroundStyle**<br />
	Background style of the popup<br />
	* **style** : \[ [TGraphicsStyle](TGraphicsStyle) \]<br />

* **MSelectedBackgroundStyle**<br />
	MSelectedX styles works only with MListSelection() state<br />
	* **style** : \[ [TGraphicsStyle](TGraphicsStyle) \]<br />

* **MEmptyMessage**<br />
	When the list is empty, display this in the center<br />
	* **message** : [Material](Material)<br />

* **MListWidth**<br />
	If width < 0 list takes all available width<br />
	(-1.0, -1.0 by default)<br />
	* **minWidth** : double<br />
	* **maxWidth** : double<br />

* **MCondensed**<br />
	Style for slimmer rows (height = 32 dp)<br />
	* **condensed** : bool<br />

* **MAddSeparators**<br />
	Add shadow and separators.<br />

* **MAddScroll**<br />
	If None(), creates TScrollInspectVisible by default.<br />
	* **scrollInpect** : Maybe\<TScrollInspectVisible\><br />

* **MCollapseUnactive**<br />

* **MListMinimize**<br />
	* **minimize** : [Transform](Transform)\<bool\><br />

* **MListMinimizedWidth**<br />
	* **width** : double<br />

* **MNoEllipsis**<br />
	72. by default<br />

* **MSideBorders**<br />
	Add borders to left and right sides of each line (16.0 by default)<br />
	* **borders** : [Transform](Transform)\<double\><br />

* **MPrimaryActionWidth**<br />
	Set width of each line`s primary action (72.0 by default)<br />
	* **width** : [Transform](Transform)\<double\><br />

