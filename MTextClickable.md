## Flow Wiki<br />

### **MTextClickable**<br />

[[/images/MTextClickable.png|MTextClickable]]<br />
```
MBaselineCols([
	MTextClickable("MTextClickable", nop, [], []),
	MFixedX(8.0),
	MTextClickable("MTextClickable", nop, [], [THovering(make(true))])
])
```
* **text** : string<br />
* **onClick** : () -> void<br />
* **style** : \[ [MClickableTextStyle](MClickableTextStyle) \]<br />
* **state** : \[ [MButtonState](MButtonState) \]<br />

