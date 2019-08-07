## Flow Wiki<br />

### **MMenuStyle**<br />


* **[MListStyle](MListStyle)**<br />

* **MOnListClick**<br />

	* **enabled** - [Transform](Transform)\<bool\> <br />
	* **onClick** - (int) -> void <br />


* **[MButtonState](MButtonState)**<br />

* **MMenuIndent**<br />
	Adds indent to every menu item, even if it has no primary action.<br />



* **MSingleSelection**<br />
	Helpers for easier selection, for advanced stuff use MListSelection<br />

	* **selected** - DynamicBehaviour\<int\> <br />


* **MDataTableFooter**<br />



* **MDataTableRow**<br />



* **MOpenMenu**<br />

	* **opened** - DynamicBehaviour\<bool\> <br />


* **MMaxHeight**<br />

	* **height** - double <br />


* **MWidthByButton**<br />



* **MBelowButton**<br />



* **MWidth**<br />

	* **width** - double <br />


* **MSelectedAlwaysOnTop**<br />

	* **emptySelection** - [MMenuLine](MMenuLine) <br />


* **MShowTooltip**<br />

	* **show** - [Transform](Transform)\<bool\> <br />


* **MCustomLineHeight**<br />
	MNoFocus();<br />

	* **height** - double <br />


* **MOpenOnClick**<br />
	Intended for MDropDownMenu.<br />



* **MMenuShift**<br />

	* **shift** - [Transform](Transform)\<Point\> <br />


* **MFixPosition**<br />
	Pin popup y coordinate : top or bottom.<br />

	* **top** - bool <br />


* **MCustomScale**<br />

	* **factor** - [Transform](Transform)\<Factor\> <br />


* **MMenuCols**<br />

	* **cols** - int <br />


* **MLabel**<br />
	Label in empty input<br />

	* **label** - string <br />


* **MLeftIcon**<br />
	Left icon<br />
	See MShowLeftButton for action button<br />

	* **icon** - string <br />


* **MSameZorder**<br />
	Don't change zorder on open menu<br />

	* **same** - bool <br />


* **MForceUpdate**<br />
	if present we allow to update current by the same value (other words use `next` instead of `nextDistinct` inside)<br />



* **MBlockClicks**<br />
	Block clicks outside menu<br />



* **MDropDownIconNearTitle**<br />
	Intended for MDropDownMenu. Get rid ogf filler between title and icon.<br />



