## Flow Wiki<br />

### **MMenuPanelStyle**<br />

MMenuPanelItems ::= MDropDownMenu, MMenu, MDropDown, MTextButton, MIconButton, MSeparator;<br />
* **MMenuPanelBackground**<br />
	* **color** : [MThemeColor](MThemeColor)<br />

* **MElevation**<br />
	Elevation on focus (8. by default)<br />
	* **elevation** : [Transform](Transform)\<double\><br />

* **MBackgroundStyle**<br />
	Background style of the popup<br />
	* **style** : \[ [TGraphicsStyle](TGraphicsStyle) \]<br />

* **MHeight**<br />
	* **height** : double<br />

* **MBorders**<br />
	* **borders** : double<br />

* **TScrollCropByContent**<br />

* **TExpandOnHover**<br />
	* **expand** : bool<br />

* **[MComponentGroupState](MComponentGroupState)**<br />
	* **[FAccessProperty](FAccessProperty)**<br />
* **AccessRole**<br />

* **AccessDescription**<br />

* **AccessKbdShortcutString**<br />

* **AccessSelectable**<br />

* **AccessCallback**<br />

* **AccessChildSelected**<br />

* **AccessFocused**<br />

* **AccessState**<br />

		* **FAccessTabindex**<br />
			* **tabindex** : [Transform](Transform)\<int\><br />

		* **FAccessEnabled**<br />
			* **enabled** : [Transform](Transform)\<bool\><br />

		* **FAccessAttribute**<br />
			* **name** : string<br />
			* **value** : [Transform](Transform)\<string\><br />

		* **FAccessStyle**<br />
			* **name** : string<br />
			* **value** : [Transform](Transform)\<string\><br />

		* **FAccessTabOrder**<br />
			* **tabOrder** : [Transform](Transform)\<\[ int \]\><br />

		* **FAccessZorder**<br />
			* **zOrder** : [Transform](Transform)\<int\><br />

		* **FAccessVisible**<br />
			* **visible** : [Transform](Transform)\<bool\><br />

* **TagName**<br />

* **LangAttribute**<br />


	* **MEnabled**<br />
		Disables inner clickable materials in most of the components<br />
		* **enabled** : [Transform](Transform)\<bool\><br />

	* **MFocusEnabled**<br />
		Enable or disable shortcuts and keys for focus, theme changer and feedback snapshots.<br />
		* **enabled** : [Transform](Transform)\<bool\><br />

	* **MClickEnabled**<br />
		Disable any mouse interaction without making component disabled<br />
		* **enabled** : [Transform](Transform)\<bool\><br />

	* **MKeysEnabled**<br />
		Disable any keyboard interaction without making component disabled<br />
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

	* **MHintMarkerEnabled**<br />
		Shows pulsing circle around some clickable elements. The circle will disappear on hover or after click on the element.<br />
		False by default.<br />
		* **enabled** : [Transform](Transform)\<bool\><br />

	* **MaterialTheme**<br />
		* **palette** : MaterialPalette<br />
		* **shape** : MaterialShapeManager<br />
		* **type** : MaterialFontManager<br />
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

* **SetRTL**<br />

	* **MScrollInfo**<br />
		* **position** : DynamicBehaviour\<Point\><br />
		* **contentWH** : [Transform](Transform)\<WidthHeight\><br />
		* **enabled** : [Transform](Transform)\<bool\><br />
		* **scrollToFocusEnabled** : [Transform](Transform)\<bool\><br />

* **THovering**<br />


