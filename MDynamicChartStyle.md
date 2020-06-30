## Flow Wiki<br />

### **MDynamicChartStyle**<br />

* **MChartTitle**<br />
	Title displayed at the top of the chart<br />
	* **title** : string<br />

* **MChartSubtitle**<br />
	Subtitle displayed below the title at the top of the chart, can be used without title<br />
	* **subtitle** : string<br />

* **MEmptyMessage**<br />
	When the list is empty, display this in the center<br />
	* **message** : [Material](Material)<br />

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

* **EscapeHTML**<br />

* **MAxesStyle**<br />
	* **x** : \[ [MAxisStyle](MAxisStyle) \]<br />
	* **y** : \[ [MAxisStyle](MAxisStyle) \]<br />

* **MInCard**<br />
	Adds elevation and background to table<br />

* **MHideLegend**<br />
	Hides chart legend at the right of the chart<br />

* **MChartCurve**<br />
	TODO: Add curve type<br />

* **MHidePoints**<br />

* **MHideValueHover**<br />
	Do not show hover for points<br />

* **MLineLabels**<br />
	Adds lines labels. Use MPointLabelStyle to customize line label style.<br />

