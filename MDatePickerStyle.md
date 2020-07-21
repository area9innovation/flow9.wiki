## Flow Wiki<br />

### **MDatePickerStyle**<br />

* **MDateMin**<br />
	* **d** : Date<br />

* **MDateMax**<br />
	* **d** : Date<br />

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

* **MDateFormat**<br />
	* **f** : string<br />

* **MMarkDays**<br />
	* **isMarked** : (**date** : Date) -> bool<br />

* **MEnabled**<br />
	Disables inner clickable materials in most of the components<br />
	* **enabled** : [Transform](Transform)\<bool\><br />

* **MYearDisabled**<br />

* **MUpdateOnClose**<br />
	Update picker behaviour only when it's closed<br />

* **MDatePickerFirstWeekDay**<br />
	* **monday** : bool<br />

