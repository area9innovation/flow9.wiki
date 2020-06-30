## Flow Wiki<br />

### **MBottomSheetStyle**<br />

* **MExpanded**<br />
	* **expanded** : DynamicBehaviour\<bool\><br />

* **MCollapsedHeight**<br />
	* **height** : [Transform](Transform)\<double\><br />

* **MSwipeEnabled**<br />
	56. by default, is restricted by half of the screen height<br />
	* **enabled** : [Transform](Transform)\<bool\><br />

* **MSwipeDownEnabled**<br />
	true by default<br />
	* **enabled** : [Transform](Transform)\<bool\><br />

* **MSwipeGap**<br />
	* **gap** : double<br />

* **MExpandingBottomSheet**<br />
	true by default<br />
	Note : MExpandingBottomSheet and MModalBottomSheet are not compatible<br />
	Creates a small info area in the right bottom corner of the screen. Opens by click.<br />
	* **title** : [Transform](Transform)\<string\><br />
	* **style** : \[ [MExpandingBottomSheetStyle](MExpandingBottomSheetStyle) \]<br />

* **MModalBottomSheet**<br />
	* **show** : DynamicBehaviour\<bool\><br />
	* **closeOnClick** : bool<br />

* **MEnabled**<br />
	Disables inner clickable materials in most of the components<br />
	* **enabled** : [Transform](Transform)\<bool\><br />

* **MAboveFloatingContent**<br />
	Bottom sheet, which is normally hidden. Works for mobile only.<br />

