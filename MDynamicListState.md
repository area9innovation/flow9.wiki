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
	* **[TScrollStyle](TScrollStyle)**<br />
		* **TScrollSetPosition**<br />
			Provides ability to move to a specific place. (Does not reflect where it is placed)<br />
			* **position** : [Transform](Transform)\<Point\><br />

		* **TScrollBound**<br />
			* **x** : [Transform](Transform)\<bool\><br />
			* **y** : [Transform](Transform)\<bool\><br />

		* **TScrollInspectVisible**<br />
			Provide insight into what is currently visible.<br />
			* **topleft** : DynamicBehaviour\<Point\><br />
			* **widthHeight** : DynamicBehaviour\<WidthHeight\><br />

		* **TScrollEnabled**<br />
			* **enabled** : [Transform](Transform)\<bool\><br />

		* **TScrollDontHandle**<br />
			Do not handle the mouse events, so they are also sent to stuff below<br />

		* **TScrollPersistent**<br />
			If false - hides scrollbars if no scroll is happening<br />
			true by default<br />
			* **persistent** : [Transform](Transform)\<bool\><br />

		* **TScrollDisableMouseWheel**<br />
			Disables Mouse Wheel<br />

		* **TReverseMouseWheel**<br />

		* **TScrollDisableOutOfBounds**<br />
			* **disable** : [Transform](Transform)\<bool\><br />

		* **TScrollKeysEnabled**<br />
			* **enabled** : [Transform](Transform)\<bool\><br />

		* **TScrollbarsVisible**<br />
			* **x** : DynamicBehaviour\<bool\><br />
			* **y** : DynamicBehaviour\<bool\><br />

		* **TScrollbars**<br />
			* **x** : TScrollbarStyle<br />
			* **y** : TScrollbarStyle<br />

		* **TExpandOnHover**<br />
			* **expand** : bool<br />

		* **TScrollBarTop**<br />

		* **TScrollBarStart**<br />

		* **TScrollCropByContent**<br />

		* **TScrollOutOfBounds**<br />
			* **x** : DynamicBehaviour\<double\><br />
			* **y** : DynamicBehaviour\<double\><br />

		* **TScrollWidthHeight**<br />
			* **content** : DynamicBehaviour\<WidthHeight\><br />
			* **box** : DynamicBehaviour\<WidthHeight\><br />

		* **TEnabled**<br />
			* **enabled** : [Transform](Transform)\<bool\><br />

		* **TOnScrolledToBottom**<br />
			* **event** : () -> void<br />

		* **TOnScrolledToSide**<br />
			* **event** : () -> void<br />

		* **TKeyFilter**<br />
			* **fn** : (**key** : KeyEvent) -> bool<br />

		* **TScrollFadeContent**<br />
			* **color** : int<br />
			* **width** : double<br />

		* **TScrollMouseEnabled**<br />
			* **enabled** : [Transform](Transform)\<bool\><br />

		* **TScrollPosition**<br />
			* **position** : DynamicBehaviour\<Point\><br />

		* **TCurrentInteractive**<br />
			* **current** : DynamicBehaviour\<Maybe\<bool\>\><br />

		* **TMouseXY**<br />
			Where is the mouse in local x,y coordinates?<br />
			* **point** : DynamicBehaviour\<Point\><br />

		* **TScrollMoving**<br />
			* **moving** : DynamicBehaviour\<bool\><br />

		* **TScrollXMoving**<br />
			* **moving** : DynamicBehaviour\<bool\><br />

		* **TScrollYMoving**<br />
			* **moving** : DynamicBehaviour\<bool\><br />

		* **TScrollInspectShowScrolling**<br />
			* **show** : DynamicBehaviour\<bool\><br />

		* **TSetRTL**<br />
			* **rtl** : bool<br />

		* **TScrollPercent**<br />
			* **percent** : DynamicBehaviour\<Point\><br />

		* **TScrollbarsAdditionalBox**<br />
			* **box** : [Transform](Transform)\<WidthHeight\><br />

		* **TScrollbarOverlapContent**<br />
			* **overlap** : bool<br />

		* **TScrollAxisEnabled**<br />
			* **x** : [Transform](Transform)\<bool\><br />
			* **y** : [Transform](Transform)\<bool\><br />


	* **MScrollToFocusEnabled**<br />
		* **enabled** : [Transform](Transform)\<bool\><br />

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


	* **MEnabled**<br />
		Disables inner clickable materials in most of the components<br />
		* **enabled** : [Transform](Transform)\<bool\><br />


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

