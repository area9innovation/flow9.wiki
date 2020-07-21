## Flow Wiki<br />

### **MEllipsisTextStyle**<br />

* **[MEllipsisStyle](MEllipsisStyle)**<br />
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


* **MMaxLines**<br />
	Sets height of the box if input is multiline<br />
	Calculates height by the content if lines parameter equals 0 or -1 (affects MTextInput only)<br />
	If lines parameter < -1, calculates height by the content but limits its height to abs(lines parameter) lines (no limits for MEllipsisText)<br />
	For example, with MMaxLines(-4) input height can grow from 1 up to 4 lines<br />
	* **lines** : int<br />

* **MTruncateFromStart**<br />

* **MTooltipMaxWidth**<br />
	* **width** : double<br />

* **MTextIsTruncated**<br />
	400. by default<br />
	* **isTruncated** : DynamicBehaviour\<bool\><br />

* **CenterAlign**<br />

* **RightAlign**<br />

* **MFullWidth**<br />
	Style for expand space between columns to full width<br />

* **InterlineSpacing**<br />

* **MTextVariants**<br />
	* **variants** : \[ string \]<br />

