## Flow Wiki<br />

### **MFabStyle**<br />

* **MFabMini**<br />
	* **mini** : bool<br />

* **MFabHalfUp**<br />

* **MLeft**<br />

* **MRight**<br />

* **MStart**<br />

* **MEnd**<br />

* **MTop**<br />

* **MBottom**<br />

* **MFabSpeedDial**<br />
	* **label** : string<br />
	* **actions** : \[ [MFabSpeedDialAction](MFabSpeedDialAction) \]<br />
	* **style** : \[ [MFabSpeedDialStyle](MFabSpeedDialStyle) \]<br />

* **FillOpacity**<br />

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


* **MIconColor**<br />
	* **color** : [MThemeColor](MThemeColor)<br />

* **TScrollInspectVisible**<br />
	Provide insight into what is currently visible.<br />
	* **topleft** : DynamicBehaviour\<Point\><br />
	* **widthHeight** : DynamicBehaviour\<WidthHeight\><br />

* **MElevation**<br />
	Elevation on focus (8. by default)<br />
	* **elevation** : [Transform](Transform)\<double\><br />

