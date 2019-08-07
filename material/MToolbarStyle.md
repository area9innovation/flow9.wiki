## Flow Wiki<br />

### **MToolbarStyle**<br />


* **[MButtonState](MButtonState)**<br />

* **MBackgroundStyle**<br />
	Background style of the popup<br />

	* **style** - \[[TGraphicsStyle](TGraphicsStyle)\] <br />


* **MItemsColor**<br />

	* **color** - [MColor](MColor) <br />


* **MElevation**<br />
	Elevation on focus (8. by default)<br />

	* **elevation** - [Transform](Transform)\<double\> <br />


* **MWidth**<br />

	* **width** - double <br />


* **MHeight**<br />

	* **height** - double <br />


* **MBackgroundImage**<br />
	Background image of card or block<br />

	* **image** - string <br />
	* **light** - bool <br />


* **MToolbarContent**<br />
	Can be bigger than toolbar size. Displayed below content of the toolbar (menu icon, title etc.).<br />

	* **content** - [Material](Material) <br />
	* **addBorders** - bool <br />


* **[MFloatingButton](MFloatingButton)**<br />
	[Material Guidelines | Floating Action Button](https://www.google.com/design/spec/components/buttons-floating-action-button.html)<br />

	* **icon** - string <br />
	* **style** - \[[MFabStyle](MFabStyle)\] <br />
	* **state** - \[[MButtonState](MButtonState)\] <br />


* **MCustomExpander**<br />

	* **expander** - [Material](Material) <br />


* **MShowExpander**<br />

	* **show** - [Transform](Transform)\<bool\> <br />


* **MToolbarBackButton**<br />

	* **button** - [Material](Material) <br />


* **MExtendedToolbar**<br />
	Gives an ability to increase toolbar`s height from current to max (128. by default) and backwards.<br />

	* **expand** - [Transform](Transform)\<bool\> <br />
	* **style** - \[[MExtendedToolbarStyle](MExtendedToolbarStyle)\] <br />


