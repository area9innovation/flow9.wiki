## Flow Wiki<br />

### **MColumnStyle**<br />

* **MHeaderStyle**<br />
	Style to define DataTable headers background and text style. textStyleSelected is useless, it is here for compability reasons.<br />
	* **background** : \[ [TGraphicsStyle](TGraphicsStyle) \]<br />
	* **textStyle** : \[ [MEllipsisTextStyle](MEllipsisTextStyle) \]<br />
	* **textStyleSelected** : \[ [MTextStyle](MTextStyle) \]<br />

* **RightAlign**<br />

* **CenterAlign**<br />

* **StartAlign**<br />

* **EndAlign**<br />

* **MSort**<br />
	Style for custom sorting<br />
	* **colCompares** : (int, int) -> int<br />

* **MAutoSort**<br />
	Auto sorting algorithm, works fine with most cases, MSort is needed only in special ones<br />

* **MMaxWidth**<br />
	Max width of the column, should be used with MFullWidth or MFullAdvanced. If less than column width, the latter wins.<br />
	* **width** : int<br />

* **MWidthByContent**<br />
	Sets column width by content width. Overrides "width" parameter and MMaxWidth.<br />

* **MWidthByContentLimited**<br />
	equal to MWidthByContentLimited(const(-1.), const(-1.))<br />
	* **minWidth** : [Transform](Transform)\<double\><br />
	* **maxWidth** : [Transform](Transform)\<double\><br />

* **MColumnCustomTitle**<br />
	-1. for unlimited<br />
	* **fn** : (**selected** : bool) -> [Material](Material)<br />

