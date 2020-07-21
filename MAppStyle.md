## Flow Wiki<br />

### **MAppStyle**<br />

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


* **MNoScroll**<br />
	Do not add a scroller for the content area<br />

* **MSwipeLeft**<br />
	gapLength - distance from the left or right of the screen where swipe is enabled<br />
	enabled - for swipe disabling in some cases (dialog or loading screens for example)<br />
	* **gapLength** : [Transform](Transform)\<double\><br />
	* **enabled** : [Transform](Transform)\<bool\><br />

* **MSwipeRight**<br />
	* **gapLength** : [Transform](Transform)\<double\><br />
	* **enabled** : [Transform](Transform)\<bool\><br />

* **TScrollInspectVisible**<br />
	Provide insight into what is currently visible.<br />
	* **topleft** : DynamicBehaviour\<Point\><br />
	* **widthHeight** : DynamicBehaviour\<WidthHeight\><br />

* **MAppStructureFlexible**<br />
	Change sidenav position corresponding to available width<br />
	MEnabled - turn this on or off (default: const(true))<br />
	MShowExpander - should the expander toggle be visible when available width is more than required and sidenav is persistant (default: const(false))<br />
	MShowToolbar - should the toolbar be visible when available width is more than required and sidenav is persistant (default: const(true))<br />
	MWidth - required width to make sidenav persistent (default: 1296.)<br />
	MPersistent - monitor current sidenav state based on available width<br />
	It is advised to use default values<br />
	* **style** : \[ [MAppStructureFlexibleStyle](MAppStructureFlexibleStyle) \]<br />

* **MFloatingToolbar**<br />
	Hides toolbar on scrolling down and shows it on scrolling up. Works only for mobile.<br />

* **MExtendedAppBar**<br />
	Extends toolbar by swiping down, when you are on the top of the screen. Default max height is 128.<br />
	* **style** : \[ [MExtendedAppBarStyle](MExtendedAppBarStyle) \]<br />

* **MAppWH**<br />
	Size of the MAppStructure<br />
	* **wh** : DynamicBehaviour\<WidthHeight\><br />

* **MContentMaxWidth**<br />
	Specify max width of the MContent after which it's scaled up<br />
	See MZoomMaxWidth for more info<br />
	* **maxWidth** : [Transform](Transform)\<double\><br />

* **MAppBarEnabled**<br />
	* **enabled** : [Transform](Transform)\<bool\><br />

* **MAddSafeArea**<br />
	Adds safe area around app structure<br />
	See MSafeArea for more info<br />
	default: true<br />
	* **add** : bool<br />

