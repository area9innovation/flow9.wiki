## Flow Wiki<br />

### **MSubListStyle**<br />

* **[MListState](MListState)**<br />
	* **MListSelection**<br />
		* **enabled** : [Transform](Transform)\<bool\><br />
		* **multiple** : bool<br />
		* **toggle** : bool<br />
		* **selected** : DynamicBehaviour\<\[ int \]\><br />

	* **MListSelectionEnabled**<br />
		* **enabled** : [Transform](Transform)\<\[ [Transform](Transform)\<bool\> \]\><br />

	* **MOnListClick**<br />
		* **enabled** : [Transform](Transform)\<bool\><br />
		* **onClick** : (int) -> void<br />

	* **MListReorder**<br />
		* **order** : DynamicBehaviour\<\[ int \]\><br />
		* **enabled** : [Transform](Transform)\<bool\><br />

	* **MListReorderHideIcon**<br />
		Hide "drag_handle" icon which added automatically by MListReorder style<br />

	* **MGrabDelay**<br />
		* **delay** : int<br />

	* **MHoverEnabled**<br />
		Disable hover<br />
		* **enabled** : [Transform](Transform)\<bool\><br />

	* **MEnabled**<br />
		Disables inner clickable materials in most of the components<br />
		* **enabled** : [Transform](Transform)\<bool\><br />

	* **IScriptRecordingEnabled**<br />
		* **enabled** : [Transform](Transform)\<bool\><br />

	* **MReorderDropSpot**<br />
		* **spot** : [Material](Material)<br />

	* **MReorderCustomDraggingOrder**<br />
		Custom drop spot for items<br />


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


* **MSelectedColor**<br />
	* **color** : [MThemeColor](MThemeColor)<br />

* **Fill**<br />

* **FillOpacity**<br />

* **MCustomExpanding**<br />
	MList will not change 'expanded' by user's click<br />

* **MNoDispose**<br />

* **MSideBorders**<br />
	Add borders to left and right sides of each line (16.0 by default)<br />
	* **borders** : [Transform](Transform)\<double\><br />

