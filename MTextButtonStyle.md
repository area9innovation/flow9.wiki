## Flow Wiki<br />

### **MTextButtonStyle**<br />

* **[MColor](MColor)**<br />
	https://www.google.com/design/spec/style/color.html#color-color-palette<br />
	To construct a color, use one of the functions below<br />
	* **color** : [MColorName](MColorName)<br />
	* **shade** : int<br />
	* **accent** : bool<br />

* **MContained**<br />

* **MOutlined**<br />

* **MButtonTextColor**<br />
	Forces button text to be white or black, works only on raised buttons.<br />
	Should be used only in cases where both colors work, MBlue(500) and MOrange(500) for example.<br />
	* **white** : bool<br />

* **MFullWidth**<br />
	Style for expand space between columns to full width<br />

* **MElevation**<br />
	Elevation on focus (8. by default)<br />
	* **elevation** : [Transform](Transform)\<double\><br />

* **MLeftIcon**<br />
	Left icon<br />
	See MShowLeftButton for action button<br />
	* **icon** : string<br />
	* **style** : \[ [MIconStyle](MIconStyle) \]<br />

* **MRightIcon**<br />
	* **icon** : string<br />
	* **style** : \[ [MIconStyle](MIconStyle) \]<br />

* **MCustomTextStyle**<br />
	Custom size and color, use MCustomFont for custom fontfamilies and opacities.<br />
	* **style** : \[ [MTextStyle](MTextStyle) \]<br />

* **MButtonPaddings**<br />
	* **left** : double<br />
	* **top** : double<br />
	* **right** : double<br />
	* **bottom** : double<br />

