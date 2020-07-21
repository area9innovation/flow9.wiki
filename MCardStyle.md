## Flow Wiki<br />

### **MCardStyle**<br />

MThemeColor - background color<br />
FillOpacity - background opacity<br />
* **MBackgroundImage**<br />
	Background image of card or block<br />
	* **image** : string<br />
	* **light** : bool<br />

* **MElevation**<br />
	Elevation on focus (8. by default)<br />
	* **elevation** : [Transform](Transform)\<double\><br />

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

* **MWidthByContent**<br />
	Sets column width by content width. Overrides "width" parameter and MMaxWidth.<br />

* **MCardWidth**<br />
	Width of the card or block<br />
	* **width** : double<br />

* **MCardHeight**<br />
	Height of the card or block<br />
	* **height** : double<br />

* **MCardAlignBottom**<br />
	Force align to bottom inside block<br />

* **MMoreMenu**<br />
	Three dot menu at top right corner (see. MMenu for structure)<br />
	* **items** : \[ [MMenuLine](MMenuLine) \]<br />
	* **state** : \[ [MMenuStyle](MMenuStyle) \]<br />

* **MCardTextColor**<br />
	Force specific text color<br />
	* **color** : [MThemeColor](MThemeColor)<br />

* **MContentBorders**<br />
	Enable or disable borders (applies to block inside too)<br />
	* **borders** : bool<br />

* **MCardNoOuterBorders**<br />
	Disable outer borders (works only for card itself not blocks)<br />

