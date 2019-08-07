## Flow Wiki<br />

### **MSliderStyle**<br />


* **[MButtonState](MButtonState)**<br />

* **[MColor](MColor)**<br />
	https://www.google.com/design/spec/style/color.html#color-color-palette<br />
	To construct a color, use one of the functions below<br />

	* **color** - [MColorName](MColorName) <br />
	* **shade** - int <br />
	* **accent** - bool <br />


* **MSliderIconLeft**<br />

	* **name** - string <br />


* **MSliderIconRight**<br />

	* **name** - string <br />


* **MSliderRange**<br />

	* **min** - double <br />
	* **max** - double <br />


* **MSliderDisplayValue**<br />

	* **display** - bool <br />


* **MSliderStep**<br />

	* **value** - double <br />


* **MSliderDiscrete**<br />



* **MWidth**<br />

	* **width** - double <br />


* **MSliderUndefined**<br />

	* **undefined** - DynamicBehaviour\<bool\> <br />


* **MCondensed**<br />
	Style for slimmer rows (height = 32 dp)<br />

	* **condensed** - bool <br />


* **MOutlineOnMinimum**<br />
	Outline slider handle on minimum value, true by default<br />

	* **outline** - bool <br />


* **MMaximizeOnHover**<br />
	Maximize slider handle when hovered, true by default<br />

	* **maximize** - bool <br />


* **MMouseDown**<br />
	Is mouse down inside slider<br />

	* **down** - DynamicBehaviour\<bool\> <br />


* **MSliderTooltip**<br />
	Slider tooltip constructed from hovered value<br />

	* **textFn** - (**v** - double) -> string <br />


* **MCustomThumb**<br />
	Use own material for thumb<br />
	It's not reasonable to track thumb size to calculate the upper border of slider<br />
	  since thumb is likely to be animated. So use your own MBorder to set upper border<br />
	  if you're not satisfied with material spec one<br />

	* **mkThumb** - (**down** - [Transform](Transform)\<bool\>, **focused** - [Transform](Transform)\<bool\>) -> [Material](Material) <br />


* **MSliderShowDiscreteValues**<br />
	By default true on mouse down or on hover if is undefined.<br />

	* **show** - [Transform](Transform)\<bool\> <br />


* **MItemsColor**<br />

	* **color** - [MColor](MColor) <br />


