## Flow Wiki<br />

### **MMultiSelectDropDownStyle**<br />

* **MNonSpecifiedString**<br />
	* **item** : string<br />

* **MMaxHeight**<br />
	* **height** : double<br />

* **MWidth**<br />
	* **width** : double<br />

* **MCustomLineHeight**<br />
	MNoFocus();<br />
	* **height** : double<br />

* **MCustomTextStyle**<br />
	Custom size and color, use MCustomFont for custom fontfamilies and opacities.<br />
	* **style** : \[ [MTextStyle](MTextStyle) \]<br />

* **MSelectedItemStyle**<br />
	* **textColor** : [MThemeColor](MThemeColor)<br />
	* **bgColor** : [MThemeColor](MThemeColor)<br />

* **MOnItemClick**<br />
	"Pick" by default<br />
	* **fn** : (**index** : int, **selected** : bool) -> void<br />

* **MAddDoneButton**<br />

* **MEnabled**<br />
	Disables inner clickable materials in most of the components<br />
	* **enabled** : [Transform](Transform)\<bool\><br />

* **MAddClearButton**<br />
	Adds an icon button, which sets current selection to non-specified (-1 for MDropDownMenu or [] for MMultiSelectDropDown).<br />

* **MShowTooltip**<br />
	* **show** : [Transform](Transform)\<bool\><br />

* **MDropDownIconNearTitle**<br />
	Intended for MDropDownMenu. Get rid of filler between title and icon.<br />

* **MCroppedButton**<br />

* **MCustomButton**<br />
	* **button** : [Material](Material)<br />

* **MLeftDecorations**<br />
	Place next to item corresponding Material, length of extraItems should be equal length of items.<br />
	* **extraItems** : \[ [Material](Material) \]<br />

* **MRightDecorations**<br />
	* **extraItems** : \[ [Material](Material) \]<br />

* **MDropDownMenuDisabledOpacity**<br />
	* **opacity** : [Transform](Transform)\<double\><br />

* **MMenuLineBorders**<br />
	Left/right borders<br />
	* **borders** : double<br />

* **MOutlined**<br />

