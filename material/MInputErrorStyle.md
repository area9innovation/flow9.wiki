## Flow Wiki<br />

### **MInputErrorStyle**<br />


* **MMaxLines**<br />
	Sets height of the box if input is multiline<br />
	Calculates height by the content if lines parameter equals 0 or -1 (affects MTextInput only)<br />
	If lines parameter < -1, calculates height by the content but limits its height to abs(lines parameter) lines (no limits for MEllipsisText)<br />
	For example, with MMaxLines(-4) input height can grow from 1 up to 4 lines<br />

	* **lines** - int <br />


* **MInputErrorColor**<br />
	error color (MErrorColor by default)<br />

	* **color** - [Transform](Transform)\<[MColor](MColor)\> <br />


* **MRequiredField**<br />
	Required Field<br />



* **MInputIsOk**<br />
	Are there any errors<br />

	* **ok** - DynamicBehaviour\<bool\> <br />


* **MInputErrorFont**<br />

	* **style** - MFontStyle <br />


