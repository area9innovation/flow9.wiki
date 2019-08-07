## Flow Wiki<br />

### **MTreeNodeStyle**<br />


* **[MButtonState](MButtonState)**<br />

* **MSelected**<br />

	* **selected** - DynamicBehaviour\<bool\> <br />


* **MExpanded**<br />

	* **expanded** - DynamicBehaviour\<bool\> <br />


* **MChildSelected**<br />

	* **selected** - DynamicBehaviour\<bool\> <br />


* **[MColor](MColor)**<br />
	https://www.google.com/design/spec/style/color.html#color-color-palette<br />
	To construct a color, use one of the functions below<br />

	* **color** - [MColorName](MColorName) <br />
	* **shade** - int <br />
	* **accent** - bool <br />


* **MShortHighlighter**<br />
	Use shorter highlighting rectangle for MTreeNode that is limited to width of separators between tree rows<br />



* **MTreeNodeCustomIcon**<br />

	* **fn** - (**isExpandedB** - DynamicBehaviour\<bool\>, **color** - [MColor](MColor)) -> [Material](Material) <br />


* **MTreeNodeCustomLine**<br />

	* **fn** - (**contentBoxB** - DynamicBehaviour\<WidthHeight\>, **color** - [MColor](MColor)) -> [Material](Material) <br />


* **MTreeNodeCustomHighlighter**<br />

	* **fn** - ([Transform](Transform)\<WidthHeight\>) -> [Material](Material) <br />


* **MTreeNodeCustomHighlighterOnHover**<br />

	* **fn** - ([Transform](Transform)\<WidthHeight\>) -> [Material](Material) <br />


* **MHighlightOnSelect**<br />

	* **enabled** - [Transform](Transform)\<bool\> <br />


