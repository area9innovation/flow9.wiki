## Flow Wiki<br />

### **MEllipsisStyle**<br />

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


* **MShowTooltip**<br />
	* **show** : [Transform](Transform)\<bool\><br />

* **MDisableOnDragging**<br />
	Hide tooltip if something is being dragged<br />

* **MMinWidth**<br />
	* **width** : double<br />

