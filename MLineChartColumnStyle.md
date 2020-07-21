## Flow Wiki<br />

### **MLineChartColumnStyle**<br />

* **[MChartColumnStyle](MChartColumnStyle)**<br />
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

	* **MColumnVisible**<br />
		* **visible** : DynamicBehaviour\<bool\><br />

	* **MColumnShowValuesOnHover**<br />
		* **show** : [Transform](Transform)\<bool\><br />

	* **MOnListClick**<br />
		* **enabled** : [Transform](Transform)\<bool\><br />
		* **onClick** : (int) -> void<br />

	* **MHideValueHover**<br />
		Do not show hover for points<br />

	* **MValuesLabels**<br />
		Adds points value labels<br />
		* **withPostfix** : bool<br />

	* **MValuesPostfix**<br />
		Postfix which is added at the end of every YAxis value<br />
		For example MValuesPostfix(" s") will produce values like "1 s", "2 s" etc.<br />
		* **postfix** : string<br />

	* **MTooltipValuesPostfix**<br />
		The same as MValuesPostfix but without vertAxis modification<br />
		* **postfix** : string<br />

	* **MPointLabel**<br />
		custom values labels<br />
		* **getLabel** : (**value** : double) -> string<br />

	* **MPointLabelStyle**<br />
		* **style** : \[ [TParagraphStyle](TParagraphStyle) \]<br />


* **MWidth**<br />
	* **width** : double<br />

* **MHidePoints**<br />

* **MPointMarker**<br />
	custom markers. only for lines<br />
	* **getMarker** : (**index** : int, **y** : double) -> [Material](Material)<br />

* **MLineType**<br />
	* **type** : [MMLineType](MMLineType)<br />

* **MChartCurve**<br />
	TODO: Add curve type<br />

* **MColumnRangeData**<br />
	* **data** : \[ Pair\<double, double\> \]<br />

* **MLineTypeChanges**<br />
	Changes line type after point with defined index.<br />
	* **changes** : \[ MLineTypeChange \]<br />

