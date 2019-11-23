## Flow Wiki<br />

### **MTreeStyle**<br />

* **MEnabled**<br />
	Disables inner clickable materials in most of the components<br />
	* **enabled** : [Transform](Transform)\<bool\><br />

* **MTreeSelection**<br />
	* **selected** : DynamicBehaviour\<Set\<\[ int \]\>\><br />

* **MTreeOrder**<br />
	* **order** : DynamicBehaviour\<\[ MTreeOrderNode\<?\> \]\><br />

* **MTreeOnOrderChange**<br />
	* **onChange** : (**newOrder** : \[ MTreeOrderNode\<?\> \]) -> void<br />

* **MTreeExpanded**<br />
	* **expanded** : DynamicBehaviour\<Set\<\[ int \]\>\><br />

* **MSingleSelection**<br />
	Helpers for easier selection, for advanced stuff use MListSelection<br />
	* **selected** : DynamicBehaviour\<int\><br />

* **MMultiSelection**<br />
	* **selected** : DynamicBehaviour\<Set\<int\>\><br />

* **[MColor](MColor)**<br />
	https://www.google.com/design/spec/style/color.html#color-color-palette<br />
	To construct a color, use one of the functions below<br />
	* **color** : [MColorName](MColorName)<br />
	* **shade** : int<br />
	* **accent** : bool<br />

* **MItemsLength**<br />
	* **length** : DynamicBehaviour\<int\><br />

* **MTreeHideSeparators**<br />

* **MTreeLazyLoad**<br />
	* **loadCount** : int<br />
	* **buildPanelFn** : Maybe\<(**onClick** : () -> void) -> [Material](Material)\><br />

