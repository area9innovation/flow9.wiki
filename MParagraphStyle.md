## Flow Wiki<br />

### **MParagraphStyle**<br />

* **TropicParagraphStyle**<br />

* **FullWidth**<br />
	Paragraph takes all available width<br />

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


* **MWidth**<br />
	* **width** : double<br />

* **Resolution**<br />
	Change text resolution multiplier<br />
	Can become blurry with resolution > 1.0 but better positioned<br />
	Helpful in cases when you need properly centered text<br />
	Works and makes sense only in js<br />
	* **resolution** : double<br />

