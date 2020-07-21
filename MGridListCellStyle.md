## Flow Wiki<br />

### **MGridListCellStyle**<br />

* **MGridListHeader**<br />
	The caption is placed at the top of the cell<br />

* **MGridListFooter**<br />
	The caption is placed at the bottom of the cell<br />

* **MGridListTextColor**<br />
	Header/footer text color<br />
	* **color** : [MThemeColor](MThemeColor)<br />

* **MGridListHeaderFooterColor**<br />
	Header/footer background color<br />
	* **color** : [MThemeColor](MThemeColor)<br />

* **FillOpacity**<br />

* **[MIconButton](MIconButton)**<br />
	[[/images/MIconButton.png|MIconButton]]<br />
	```
	MBaselineCols([
		MTextClickable("MTextClickable", nop, [], []),
		MFixedX(8.0),
		MTextClickable("MTextClickable", nop, [], [THovering(make(true))])
	])
	```
	MIconButton by default has borders that are half of its size, to override this use MIconButtonBorder.<br />
	* **name** : string<br />
		Name of the icon from [Material Icons](https://material.io/resources/icons/) <br />
	* **onClick** : () -> void<br />
	* **style** : \[ [MIconButtonStyle](MIconButtonStyle) \]<br />
	* **state** : \[ [MButtonState](MButtonState) \]<br />

* **MGridListIconRight**<br />
	Place the secondary action icon at the top/bottom right corner (default)<br />

* **MGridListIconLeft**<br />
	Place the secondary action icon at the top/bottom left corner<br />

* **MGridListZoomContainer**<br />
	Container for TZoomToFill when making MGridListCell background<br />
	* **container** : [Tropic](Tropic)<br />

