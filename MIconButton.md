## Flow Wiki<br />

### **MIconButton**<br />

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
	Name of the icon from [Material Icons](https://www.google.com/design/icons/) <br />
* **onClick** : () -> void<br />
* **style** : \[ [MIconButtonStyle](MIconButtonStyle) \]<br />
* **state** : \[ [MButtonState](MButtonState) \]<br />

