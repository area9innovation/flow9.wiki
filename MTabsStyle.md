## Flow Wiki<br />

### **MTabsStyle**<br />

* **MFontStyle**<br />

* **MItemsColor**<br />
	* **color** : [MThemeColor](MThemeColor)<br />

* **MBackgroundStyle**<br />
	Background style of the popup<br />
	* **style** : \[ [TGraphicsStyle](TGraphicsStyle) \]<br />

* **MTabsBackgroundStyle**<br />
	Background style of the tabs<br />
	* **style** : \[ [TGraphicsStyle](TGraphicsStyle) \]<br />

* **MTabsContentBackgroundStyle**<br />
	Background style of the tabs content<br />
	* **style** : \[ [TGraphicsStyle](TGraphicsStyle) \]<br />

* **MTabsIndicatorColor**<br />
	The color of the line under the selected tab<br />
	* **color** : [MThemeColor](MThemeColor)<br />

* **MTabIndicatorOnTop**<br />
	Sets tab indicator line above the tab label. By default it is situated below.<br />

* **MLargeView**<br />
	For 320dp max width (256dp by default)<br />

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


* **FillOpacity**<br />

* **MElevation**<br />
	Elevation on focus (8. by default)<br />
	* **elevation** : [Transform](Transform)\<double\><br />

* **MNoDispose**<br />

* **MPreRender**<br />
	Pre render content of the tabs and don't dispose it while switching tabs<br />

* **MCustomWidth**<br />
	* **minWidth** : double<br />
	* **maxWidth** : double<br />

* **MShowTooltip**<br />
	* **show** : [Transform](Transform)\<bool\><br />

* **MTabsPanelButton**<br />
	* **button** : [Material](Material)<br />
	* **alignRight** : bool<br />

* **MTabsAddAction**<br />
	* **action** : (int) -> [Material](Material)<br />

* **MMaxHeight**<br />
	* **height** : double<br />

* **MListReorder**<br />
	* **order** : DynamicBehaviour\<\[ int \]\><br />
	* **enabled** : [Transform](Transform)\<bool\><br />

* **MGrabDelay**<br />
	* **delay** : int<br />

* **MNoScroll**<br />
	Do not add a scroller for the content area<br />

* **TScrollInspectVisible**<br />
	Provide insight into what is currently visible.<br />
	* **topleft** : DynamicBehaviour\<Point\><br />
	* **widthHeight** : DynamicBehaviour\<WidthHeight\><br />

* **MWidth**<br />
	* **width** : double<br />

* **MTabsNoDimming**<br />
	Do not dim tabs without focus<br />

* **MTabsVerticalSeparators**<br />
	* **width** : double<br />
	* **color** : [MThemeColor](MThemeColor)<br />

* **MTabsHorizontalSeparator**<br />
	* **height** : double<br />
	* **selectedColor** : [MThemeColor](MThemeColor)<br />
	* **notSelectedColor** : [MThemeColor](MThemeColor)<br />

* **MTabsIconLeftAlign**<br />

* **MTabsAlign**<br />
	* **direction** : CommonAlignment<br />

