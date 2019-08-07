## Flow Wiki<br />

### **MLineStyle**<br />


* **[MColor](MColor)**<br />
	https://www.google.com/design/spec/style/color.html#color-color-palette<br />
	To construct a color, use one of the functions below<br />

	* **color** - [MColorName](MColorName) <br />
	* **shade** - int <br />
	* **accent** - bool <br />


* **FillOpacity**<br />

* **MWidth**<br />

	* **width** - double <br />


* **MLineType**<br />

	* **type** - [MMLineType](MMLineType) <br />


* **MHidePoints**<br />



* **MPointLabel**<br />
	custom values labels<br />

	* **getLabel** - (**value** - double) -> string <br />


* **MPointLabelStyle**<br />

	* **style** - \[[TParagraphStyle](TParagraphStyle)\] <br />


* **MPointMarker**<br />
	custom markers. only for lines<br />

	* **getMarker** - (**index** - int, **y** - double) -> [Material](Material) <br />


