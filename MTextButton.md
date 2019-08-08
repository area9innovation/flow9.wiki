## Flow Wiki<br />

### **MTextButton**<br />

[[/images/MTextButton.png|MTextButton]]<br />
```
MBaselineCols([
	MTextButton("MTEXTBUTTON", nop, [], []),
	MFixedX(8.0),
	MTextButton("MTEXTBUTTON", nop, [], [THovering(make(true))]),
	MFixedX(8.0),
	MTextButton("MTEXTBUTTON", nop, [MButtonRaised()], []),
	MFixedX(8.0),
	MTextButton("MTEXTBUTTON", nop, [MButtonRaised()], [THovering(make(true))])
])
```
Buttons (see also under Icons)<br />
[Material Guidelines | Buttons](https://www.google.com/design/spec/components/buttons.html)<br />
* **text** : string<br />
* **onClick** : () -> void<br />
* **style** : \[ [MTextButtonStyle](MTextButtonStyle) \]<br />
* **state** : \[ [MButtonState](MButtonState) \]<br />

