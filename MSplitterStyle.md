## Flow Wiki<br />

### **MSplitterStyle**<br />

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


* **MSplitterHandleColor**<br />
	* **color** : [MThemeColor](MThemeColor)<br />

* **MSplitterSeparatorSize**<br />
	* **size** : double<br />

* **MSplitterSizeWatcher**<br />
	* **size** : DynamicBehaviour\<double\><br />

* **MSplitterDontHandle**<br />
	Do not handle the mouse events, so they are also sent to lower level<br />

* **MSplitterSize**<br />
	* **min1** : double<br />
	* **max1** : double<br />
	* **min2** : double<br />
	* **max2** : double<br />

* **MEnabled**<br />
	Disables inner clickable materials in most of the components<br />
	* **enabled** : [Transform](Transform)\<bool\><br />

* **MSplitterValue**<br />
	Should grow from 0.0 to 1.0<br />
	* **percent** : DynamicBehaviour\<double\><br />

* **MSplitterHorizontal**<br />

* **MFocusId**<br />
	Set MFocus id which acts also as taborder inside parent MFocusGroup<br />
	Components with same MFocusId inside same parent can cause problems<br />
	* **id** : [Transform](Transform)\<int\><br />

* **MSplitterWidthHeight**<br />
	* **left** : DynamicBehaviour\<WidthHeight\><br />
	* **right** : DynamicBehaviour\<WidthHeight\><br />

