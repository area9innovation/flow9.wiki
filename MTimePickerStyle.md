## Flow Wiki<br />

### **MTimePickerStyle**<br />

* **MTimeAMPM**<br />
	true - 12 hour time with AM/PM selection<br />
	false - 24 hour time<br />
	* **ampm** : bool<br />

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


* **MDialogAlbum**<br />
	* **album** : bool<br />

* **MDialogButtons**<br />
	false by default, starts from Sunday<br />
	* **buttons** : \[ [MDialogButton](MDialogButton) \]<br />

* **MEnabled**<br />
	Disables inner clickable materials in most of the components<br />
	* **enabled** : [Transform](Transform)\<bool\><br />

* **MTimeMin**<br />
	* **t** : Time<br />

* **MTimeMax**<br />
	* **t** : Time<br />

* **MTimeSeconds**<br />
	Enables seconds in timepicker<br />
	False by default<br />
	* **enabled** : bool<br />

* **MUpdateOnClose**<br />
	Update picker behaviour only when it's closed<br />

