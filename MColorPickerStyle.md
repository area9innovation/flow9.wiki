## Flow Wiki<br />

### **MColorPickerStyle**<br />

* **[MColorPickerMultiSelectStyle](MColorPickerMultiSelectStyle)**<br />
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


	* **MDialogButtons**<br />
		false by default, starts from Sunday<br />
		* **buttons** : \[ [MDialogButton](MDialogButton) \]<br />

	* **MColorPickerAdditionalColors**<br />
		Show additional color palette<br />
		* **colors** : [Transform](Transform)\<\[ [MColor](MColor) \]\><br />

	* **MCustomColorPickerDialog**<br />
		Embed custom color picker dialog within material color picker<br />
		* **button** : [MTextButton](MTextButton)<br />
		* **pick** : ([MColor](MColor)) -> void<br />

	* **MEnabled**<br />
		Disables inner clickable materials in most of the components<br />
		* **enabled** : [Transform](Transform)\<bool\><br />

	* **MUpdateOnClose**<br />
		Update picker behaviour only when it's closed<br />

	* **MClearCustomColorsButtons**<br />
		* **removeColor** : ([MColor](MColor)) -> void<br />
		* **removeAllColors** : () -> void<br />

	* **MColorPickerDisableMainPalette**<br />
		If this style is present, there are additional colors only.<br />


* **[MColorPickerType](MColorPickerType)**<br />
	* **MaterialColorPicker**<br />
		Only material colors<br />

	* **MRGBPicker**<br />
		Picker with sliders<br />


* **MShowPreviousColor**<br />
	by default<br />
	Show previous color in header<br />
	* **show** : bool<br />

* **MOpacityPicker**<br />
	* **opacity** : DynamicBehaviour\<double\><br />

