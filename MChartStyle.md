## Flow Wiki<br />

### **MChartStyle**<br />

* **MChartTitle**<br />
	Title displayed at the top of the chart<br />
	* **title** : string<br />

* **MChartSubtitle**<br />
	Subtitle displayed below the title at the top of the chart, can be used without title<br />
	* **subtitle** : string<br />

* **MYAxisCaption**<br />
	Caption of the YAxis displayed at the left of the chart<br />
	* **caption** : string<br />

* **MShowVerticalLines**<br />
	Show vertical lines<br />

* **MShowHorizontalLines**<br />
	Show horizontal lines<br />

* **MChartCurve**<br />
	TODO: Add curve type<br />

* **MHideLegend**<br />
	Hides chart legend at the right of the chart<br />

* **MXAxisScope**<br />
	Min and max values of the corresponding axis<br />
	* **xAxisMin** : double<br />
	* **xAxisMax** : double<br />

* **MYAxisScope**<br />
	* **yAxisMin** : double<br />
	* **yAxisMax** : double<br />

* **MValuesPostfix**<br />
	Postfix which is added at the end of every YAxis value<br />
	For example MValuesPostfix(" s") will produce values like "1 s", "2 s" etc.<br />
	* **postfix** : string<br />

* **MTooltipValuesPostfix**<br />
	The same as MValuesPostfix but without vertAxis modification<br />
	* **postfix** : string<br />

* **MXAxisIsDate**<br />
	XAxis values are timestamps and converted into date<br />

* **MChartScale**<br />
	Chart items scalling<br />
	* **scale** : double<br />

* **MXAxisVertical**<br />
	Display xAxis values vertically<br />

* **MYAxisValuesOnLines**<br />
	Display yAxis values on lines<br />

* **MInCard**<br />
	Adds elevation and background to table<br />

* **MEmptyMessage**<br />
	When the list is empty, display this in the center<br />
	* **message** : [Material](Material)<br />

* **MValuesLabels**<br />
	Adds points value labels<br />
	* **withPostfix** : bool<br />

* **MLineLabels**<br />
	Adds lines labels. Use MPointLabelStyle to customize line label style.<br />

* **WidthHeight**<br />
	* **width** : double<br />
	* **height** : double<br />

* **MChartType**<br />
	* **chartType** : \[ [MMChartType](MMChartType) \]<br />

* **MBarWidth**<br />
	Width of the bars, 4. by default<br />
	gapWidth - distance between bars, 1. by default<br />
	* **width** : double<br />
	* **gapWidth** : double<br />

* **MOnChartClick**<br />
	* **click** : \[ (int) -> void \]<br />

* **MXAxisGridStep**<br />
	Custom steps for grid<br />
	* **step** : double<br />

* **MYAxisGridStep**<br />
	* **step** : double<br />

* **MChartLinesStyle**<br />
	Color, opacity and width of the chart lines in their order. Opacity by default is 1.0. Width by default is 2.0.<br />
	Colors by default are taken from standart : MBlue(500), MOrange(500), MGreen(500), MPurple(500),<br />
	MRed(500), MTeal(500), MLime(500), MBrown(500), MCyan(500)<br />
	* **style** : \[\[ [MLineStyle](MLineStyle) \]\]<br />

* **MLinesColors**<br />
	Obsolete. Use MThemeColor into MChartLinesStyle instead of it. Needs for backward compatibility into cog9platform.<br />
	* **colors** : \[ [MThemeColor](MThemeColor) \]<br />

* **MXAxisValuesMove**<br />
	Moving of the crossing point of the axes<br />
	* **value** : double<br />

* **MYAxisValuesMove**<br />
	* **value** : double<br />

* **MHideYAxisValues**<br />
	Hide the values of YAxis<br />

* **MHideValueHover**<br />
	Do not show hover for points<br />

* **MXAxisStyle**<br />
	styles for MChartData.rows<br />
	[[MCaptionColumn()], [MTitle(), MRed(700)], ...]<br />
	* **style** : \[\[ [MTextStyle](MTextStyle) \]\]<br />

* **MXAxisValuesTranslate**<br />
	Move xAxis values<br />
	* **point** : [Transform](Transform)\<Point\><br />

* **MHidePoints**<br />

* **EscapeHTML**<br />

