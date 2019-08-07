## Flow Wiki<br />

### **MMenuPanelStyle**<br />

MMenuPanelItems ::= MDropDownMenu, MMenu, MDropDown, MTextButton, MIconButton, MSeparator;<br />

* **MMenuPanelBackground**<br />

	* **color** - [MColor](MColor) <br />


* **MElevation**<br />
	Elevation on focus (8. by default)<br />

	* **elevation** - [Transform](Transform)\<double\> <br />


* **MBackgroundStyle**<br />
	Background style of the popup<br />

	* **style** - \[[TGraphicsStyle](TGraphicsStyle)\] <br />


* **MHeight**<br />

	* **height** - double <br />


* **MBorders**<br />

	* **borders** - double <br />


* **TScrollCropByContent**<br />

* **TExpandOnHover**<br />

* **MFocusEnabled**<br />
	Enable or disable shortcuts and keys for focus, theme changer and feedback snapshots.<br />

	* **enabled** - [Transform](Transform)\<bool\> <br />


* **MFocused**<br />
	Shows is this component focused<br />
	Also allows to set focus<br />

	* **focused** - DynamicBehaviour\<bool\> <br />


