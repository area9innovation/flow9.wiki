## Flow Wiki<br />

### **MCardBlock**<br />


* **MRichMediaBlock**<br />
	Block for custom material<br />

	* **content** - [Material](Material) <br />
	* **style** - \[[MCardStyle](MCardStyle)\] <br />


* **MActionBlock**<br />
	Block for actions (icon buttons, buttons etc.). left, right - items aligned to the left or right<br />

	* **left** - \[[Material](Material)\] <br />
	* **right** - \[[Material](Material)\] <br />
	* **style** - \[[MCardStyle](MCardStyle)\] <br />


* **MPrimaryTextBlock**<br />
	Title with subtitle<br />

	* **title** - string <br />
	* **text** - string <br />
	* **style** - \[[MCardStyle](MCardStyle)\] <br />


* **MSupportingTextBlock**<br />
	Subtitle<br />

	* **text** - string <br />
	* **style** - \[[MCardStyle](MCardStyle)\] <br />


* **[MCard](MCard)**<br />
	<br />
	Cards<br />
	<br />
	[Material Guidelines | Cards](https://www.google.com/design/spec/components/cards.html)<br />

	* **blocks** - \[[MCardBlock](MCardBlock)\] <br />
	* **style** - \[[MCardStyle](MCardStyle)\] <br />
	* **state** - \[[MButtonState](MButtonState)\] <br />


* **MSeparatorBlock**<br />
	Horizontal or vertical line<br />



* **MExpanderBlock**<br />
	Expander<br />

	* **header** - [Material](Material) <br />
	* **details** - () -> [Material](Material) <br />
	* **expander** - DynamicBehaviour\<bool\> <br />
	* **expanderStyle** - \[[MExpanderStyle](MExpanderStyle)\] <br />


* **TEmpty**<br />
	Practically exact copies of Form<br />



