## Flow Wiki<br />

### **MClickableTextStyle**<br />

* **[MTextStyle](MTextStyle)**<br />
* **MFontStyle**<br />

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


	* **MDynamicColor**<br />
		* **color** : [Transform](Transform)\<[MColor](MColor)\><br />

	* **MTextDisabled**<br />

* **Underlined**<br />

* **EscapeHTML**<br />

* **LetterSpacing**<br />

* **TagName**<br />

* **LangAttribute**<br />


* **MFullWidth**<br />
	Style for expand space between columns to full width<br />

* **MButtonPaddings**<br />
	* **left** : double<br />
	* **top** : double<br />
	* **right** : double<br />
	* **bottom** : double<br />

* **MButtonBorders**<br />
	MButtonPaddings(8., 4., 8., 4.) by default<br />
	Don't use MButtonBorders, it will be removed soon. Use MButtonPaddings<br />
	* **left** : double<br />
	* **top** : double<br />
	* **right** : double<br />
	* **bottom** : double<br />

* **MBackgroundStyle**<br />
	Background style of the popup<br />
	* **style** : \[ [TGraphicsStyle](TGraphicsStyle) \]<br />

* **MElevation**<br />
	Elevation on focus (8. by default)<br />
	* **elevation** : [Transform](Transform)\<double\><br />

* **MLeftIcon**<br />
	Left icon<br />
	See MShowLeftButton for action button<br />
	* **icon** : string<br />
	* **style** : \[ [MIconStyle](MIconStyle) \]<br />

* **MRightIcon**<br />
	* **icon** : string<br />
	* **style** : \[ [MIconStyle](MIconStyle) \]<br />

