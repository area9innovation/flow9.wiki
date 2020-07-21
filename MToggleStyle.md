## Flow Wiki<br />

### **MToggleStyle**<br />

* **[MIconButtonStyle](MIconButtonStyle)**<br />
	* **[MIconStyle](MIconStyle)**<br />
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

		* **MIconSize**<br />
			Width and height of the icon<br />
			24px by default<br />
			* **size** : double<br />

		* **MIconDisabled**<br />

		* **MCircleBackground**<br />
			* **color** : [MThemeColor](MThemeColor)<br />
			* **size** : double<br />

		* **MElevation**<br />
			Elevation on focus (8. by default)<br />
			* **elevation** : [Transform](Transform)\<double\><br />

		* **MIconCounter**<br />
			* **value** : [Transform](Transform)\<int\><br />
			* **style** : \[ [MIconCounterStyle](MIconCounterStyle) \]<br />

* **FontFamily**<br />

		* **MIconicFont**<br />
			Used to display not yet fully loaded iconic font in the editor<br />
			* **font** : IconicFont<br />


	* **MIconButtonBorder**<br />
		Inner borders of the button<br />
		Half the size of the icon by default<br />
		* **border** : double<br />


* **MToggleFalseIcon**<br />
	* **icon** : string<br />
	* **style** : \[ [MIconStyle](MIconStyle) \]<br />

* **MAnimatedIcon**<br />

