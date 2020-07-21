## Flow Wiki<br />

### **MLineStyle**<br />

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

* **MWidth**<br />
	* **width** : double<br />

* **MLineType**<br />
	* **type** : [MMLineType](MMLineType)<br />

* **MHidePoints**<br />

* **MPointLabel**<br />
	custom values labels<br />
	* **getLabel** : (**value** : double) -> string<br />

* **MPointLabelStyle**<br />
	* **style** : \[ [TParagraphStyle](TParagraphStyle) \]<br />

* **MPointMarker**<br />
	custom markers. only for lines<br />
	* **getMarker** : (**index** : int, **y** : double) -> [Material](Material)<br />

