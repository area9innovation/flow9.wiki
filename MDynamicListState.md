## Flow Wiki<br />

### **MDynamicListState**<br />

* **IScriptRecordingEnabled**<br />
	* **enabled** : [Transform](Transform)\<bool\><br />

* **MListSelection**<br />
	* **enabled** : [Transform](Transform)\<bool\><br />
	* **multiple** : bool<br />
	* **toggle** : bool<br />
	* **selected** : DynamicBehaviour\<\[ int \]\><br />

* **MListSelectionEnabled**<br />
	* **enabled** : [Transform](Transform)\<\[ [Transform](Transform)\<bool\> \]\><br />

* **MOnListClick**<br />
	* **enabled** : [Transform](Transform)\<bool\><br />
	* **onClick** : (int) -> void<br />

* **MHoverEnabled**<br />
	Disable hover<br />
	* **enabled** : [Transform](Transform)\<bool\><br />

* **MItemsHeights**<br />
	* **height** : (int) -> [Transform](Transform)\<double\><br />

* **[MScrollStyle](MScrollStyle)**<br />
* **TScrollStyle**<br />

	* **MScrollToFocusEnabled**<br />
		* **enabled** : [Transform](Transform)\<bool\><br />

	* **[MComponentGroupState](MComponentGroupState)**<br />
		* **MEnabled**<br />
			Disables inner clickable materials in most of the components<br />
			* **enabled** : [Transform](Transform)\<bool\><br />

		* **MFocusEnabled**<br />
			Enable or disable shortcuts and keys for focus, theme changer and feedback snapshots.<br />
			* **enabled** : [Transform](Transform)\<bool\><br />

		* **MClickEnabled**<br />
			Disable any mouse interaction without making component disabled<br />
			* **enabled** : [Transform](Transform)\<bool\><br />

		* **IScriptBehaviour**<br />
			* **name** : string<br />
			* **beh** : DynamicBehaviour\<flow\><br />
			* **type** : [IScriptRecordType](IScriptRecordType)<br />

		* **MFocusName**<br />
			* **name** : string<br />

		* **MActive**<br />
			* **active** : DynamicBehaviour\<bool\><br />

		* **MChildActive**<br />
			Is there any child being focused, hovered or pressed (i.e. interacted by user)<br />
			* **active** : DynamicBehaviour\<bool\><br />

		* **MFocusId**<br />
			Set MFocus id which acts also as taborder inside parent MFocusGroup<br />
			Components with same MFocusId inside same parent can cause problems<br />
			* **id** : [Transform](Transform)\<int\><br />

		* **MFocused**<br />
			Shows is this component focused<br />
			Also allows to set focus<br />
			* **focused** : DynamicBehaviour\<bool\><br />

* **AccessRole**<br />

		* **FAccessAttribute**<br />
			* **name** : string<br />
			* **value** : [Transform](Transform)\<string\><br />

		* **IScriptId**<br />
			* **id** : string<br />

		* **IScriptRecordingEnabled**<br />
			* **enabled** : [Transform](Transform)\<bool\><br />

		* **MFocusVertical**<br />
			Switch focus using up and down arrows<br />
			* **vertical** : bool<br />

		* **MFocusHorizontal**<br />
			Switch focus using left and right arrows<br />
			* **horizontal** : bool<br />

		* **MZorder**<br />
			* **zorder** : [Transform](Transform)\<int\><br />

		* **MAccessOneWayConnection**<br />
			* **focusedPopup** : bool<br />

		* **MaterialTheme**<br />
			* **palette** : MaterialPalette<br />
			* **shape** : MaterialShapeManager<br />
			* **type** : MaterialTypeManager<br />
			* **enableAnimations** : bool<br />
			* **enableRipple** : bool<br />

		* **MLightBackground**<br />
			Change material dark/light theme<br />
			* **light** : bool<br />

		* **MGetParent**<br />
			* **parent** : DynamicBehaviour\<Maybe\<MFocusGroup\>\><br />

		* **MSetParent**<br />
			* **parent** : [Transform](Transform)\<Maybe\<MFocusGroup\>\><br />

		* **UpdateMaterialTheme**<br />
			Create new MaterialTheme from the parent's one<br />
			* **fn** : (MaterialTheme) -> MaterialTheme<br />

		* **MSetRTL**<br />
			* **rtl** : bool<br />



* **MListReorder**<br />
	* **order** : DynamicBehaviour\<\[ int \]\><br />
	* **enabled** : [Transform](Transform)\<bool\><br />

* **MListReorderHideIcon**<br />
	Hide "drag_handle" icon which added automatically by MListReorder style<br />

* **MGrabDelay**<br />
	* **delay** : int<br />

* **MNoScroll**<br />
	Do not add a scroller for the content area<br />

* **MReorderDropSpot**<br />
	* **spot** : [Material](Material)<br />

* **MReorderCustomDraggingOrder**<br />
	Custom drop spot for items<br />

