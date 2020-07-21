## Flow Wiki<br />

### **MTextInputState**<br />

* **[MButtonState](MButtonState)**<br />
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


	* **[MouseOnDownAroundState](MouseOnDownAroundState)**<br />
		* **MOnClick**<br />
			Only one type of MOnClick* is called when several conflicting styles are used.<br />
			For example if button has MOnClick and MOnTripleClick, only MOnTripleClick on triple click.<br />
			If click starts some async task, then consider to use MOnClickAsync instead<br />
			* **click** : () -> void<br />

		* **MOnMiddleClick**<br />
			* **click** : () -> void<br />

		* **MOnRightClick**<br />
			* **click** : () -> void<br />

		* **MMousePosition**<br />
			Mouse coordinates inside component<br />
			* **point** : DynamicBehaviour\<Point\><br />

		* **MOnDoubleClick**<br />
			* **click** : () -> void<br />

		* **MOnTripleClick**<br />
			* **click** : () -> void<br />

		* **MOnClickAsync**<br />
			Blocks button till the end of async action started by the click<br />
			* **click** : (() -> void) -> void<br />

		* **MOnLongClick**<br />
			* **click** : () -> void<br />

		* **MOnLongTouch**<br />
			* **touch** : () -> void<br />

		* **MLongTouchDelay**<br />
			* **delay** : int<br />

		* **MOnTouch**<br />
			ms, 500 by default<br />
			* **delay** : int<br />
			* **touch** : () -> void<br />

		* **MDisableHover**<br />

		* **MInteractionId**<br />
			Id used in manager.currentInteractionItemID<br />
			* **id** : int<br />

		* **MPassClicks**<br />
			Pass clicks to elements below<br />

		* **MAdditionalRollOutCheck**<br />
			Additional check for roll out<br />
			Useful in cases when your component translated to different point while mouse inside<br />

		* **MMobileForceHover**<br />
			Force hover on mobile<br />

* **TButtonState**<br />

		* **MEnabled**<br />
			Disables inner clickable materials in most of the components<br />
			* **enabled** : [Transform](Transform)\<bool\><br />

		* **MOnMouseDown**<br />
			* **down** : (**point** : Point, **inside** : bool) -> void<br />

		* **MOnMouseUp**<br />
			* **up** : (**point** : Point, **inside** : bool) -> void<br />

		* **MInteractionsOnTop**<br />
			Move interactions on top of the component<br />

		* **MRightDown**<br />
			* **down** : DynamicBehaviour\<bool\><br />

		* **MMiddleDown**<br />
			* **down** : DynamicBehaviour\<bool\><br />


	* **MFocusEnabled**<br />
		Enable or disable shortcuts and keys for focus, theme changer and feedback snapshots.<br />
		* **enabled** : [Transform](Transform)\<bool\><br />

	* **MForceFocusEnabled**<br />
		Force focus enabled<br />
		* **enabled** : [Transform](Transform)\<bool\><br />

	* **MFocusOnPrevious**<br />
		Focus on previously focused item after focus is lost on current<br />

	* **MShortcut**<br />
		Keyboard shortcut to active the button<br />
		* **shortcut** : string<br />

	* **MShortcutKeyCodeComparison**<br />
		Compare shortcuts by keycode instead of utf-8 character.<br />

	* **MShortcutPreventDefault**<br />
		Call preventDefault<br />

	* **MDefaultShortcutEnabled**<br />
		Enable default enter/space apply shortcut<br />
		True by default<br />
		* **enabled** : [Transform](Transform)\<bool\><br />

	* **[MRippleStyle](MRippleStyle)**<br />
		* **MRippleColor**<br />
			Color of the ripple<br />
			* **color** : [Transform](Transform)\<[MThemeColor](MThemeColor)\><br />

		* **MRippleOpacity**<br />
			Opacity of the ripple<br />
			* **opacity** : [Transform](Transform)\<double\><br />

		* **MRippleType**<br />
			Inspector<br />
			Type of the ripple animation<br />
			* **type** : [Transform](Transform)\<[RippleType](RippleType)\><br />

		* **MRipplePosition**<br />
			Position of top left corner of the ripple<br />
			* **position** : [Transform](Transform)\<Point\><br />

		* **MRippleShape**<br />
			* **component** : string<br />

		* **MRippleOverlay**<br />
			* **overlay** : bool<br />

		* **MRippleWidthHeight**<br />
			* **wh** : [Transform](Transform)\<WidthHeight\><br />

		* **MRippleFocused**<br />
			default: true<br />
			* **focused** : [Transform](Transform)\<bool\><br />

		* **MRippleHovered**<br />
			* **hovered** : [Transform](Transform)\<bool\><br />

		* **MRippleSelected**<br />
			* **selected** : [Transform](Transform)\<bool\><br />

		* **MEnabled**<br />
			Disables inner clickable materials in most of the components<br />
			* **enabled** : [Transform](Transform)\<bool\><br />

		* **MRipplePercents**<br />
			* **growth** : DynamicBehaviour\<double\><br />
			* **fade** : DynamicBehaviour\<double\><br />


	* **MFocusOnDown**<br />
		Set focus to true on mouse down inside<br />
		* **enabled** : ref bool<br />

	* **MKeepFocusOnDown**<br />
		Doen't drop focus on mouse down inside<br />
		* **enabled** : ref bool<br />

	* **MHighlightOnFocus**<br />
		Add highlight if focused, selected or hovered<br />
		* **enabled** : [Transform](Transform)\<bool\><br />

	* **MHighlightOnHover**<br />
		* **enabled** : [Transform](Transform)\<bool\><br />

	* **MHighlightOnSelect**<br />
		* **enabled** : [Transform](Transform)\<bool\><br />

	* **MCursorShape**<br />
		Shape of the cursor inside, disabled if MEnabled is disabled too<br />
		* **shape** : [Transform](Transform)\<CursorShape\><br />

	* **MClickEnabled**<br />
		Disable any mouse interaction without making component disabled<br />
		* **enabled** : [Transform](Transform)\<bool\><br />

	* **MHoverEnabled**<br />
		Disable hover<br />
		* **enabled** : [Transform](Transform)\<bool\><br />

	* **MShortcutFilter**<br />
		Function to decide if shortcut should be handled or not<br />
		* **filterFn** : (**focused** : bool, **keyEvent** : KeyEvent) -> bool<br />

	* **MTooltipText**<br />
		Simple tooltip<br />
		* **text** : [Transform](Transform)\<string\><br />

	* **MFocused**<br />
		Shows is this component focused<br />
		Also allows to set focus<br />
		* **focused** : DynamicBehaviour\<bool\><br />

	* **MSelected**<br />
		* **selected** : DynamicBehaviour\<bool\><br />

	* **MActive**<br />
		* **active** : DynamicBehaviour\<bool\><br />

	* **MKeepFocusOnClickOut**<br />
		Keep focus on clicks outside this component<br />

	* **IScriptBehaviour**<br />
		* **name** : string<br />
		* **beh** : DynamicBehaviour\<flow\><br />
		* **type** : [IScriptRecordType](IScriptRecordType)<br />

	* **IScriptId**<br />
		* **id** : string<br />

	* **IScriptRecordingEnabled**<br />
		* **enabled** : [Transform](Transform)\<bool\><br />

	* **MFocusId**<br />
		Set MFocus id which acts also as taborder inside parent MFocusGroup<br />
		Components with same MFocusId inside same parent can cause problems<br />
		* **id** : [Transform](Transform)\<int\><br />

	* **MAddFocusGroup**<br />
		Wrap constructed MFocus and constructed content with MFocusGroup<br />
		* **add** : bool<br />

	* **MGetFocus**<br />
		Get contructed inside the component MFocus<br />
		* **getFn** : (MFocus) -> void<br />

	* **MElevation**<br />
		Elevation on focus (8. by default)<br />
		* **elevation** : [Transform](Transform)\<double\><br />

	* **MFocusName**<br />
		* **name** : string<br />

	* **MButtonTitle**<br />
		* **title** : [Transform](Transform)\<string\><br />

	* **MOnFocus**<br />
		Called when component gets or loses focus<br />
		* **onFocus** : (**focus** : bool) -> void<br />


* **MHelperText**<br />
	Helper text displayed below the input<br />
	If persistent is false, helper text is hidden when there is no focus on the input<br />
	* **text** : [Transform](Transform)\<Maybe\<string\>\><br />
	* **persistent** : bool<br />

* **TTextInputState**<br />

* **MInputError**<br />
	* **text** : [Transform](Transform)\<Maybe\<Pair\<string, bool\>\>\><br />
	* **style** : \[ [MInputErrorStyle](MInputErrorStyle) \]<br />

* **MInputShowPassword**<br />
	Adds showPassword icon, added by default to PasswordType input<br />
	* **show** : DynamicBehaviour\<bool\><br />

* **MInputFilter**<br />
	Helper for error without content filtering<br />
	Also check passwordFilter and emailFilter in material_textinput_state.flow<br />
	MInputError(text : Transform<Maybe<string>>, style : [MInputErrorStyle]) -> MInputErrorFilter {<br />
		MInputErrorFilter(\c, __ -> Pair(c, fselect(text, FLift(\t -> eitherMap(t, \t0 -> Some(Pair(t0, false)), None())))), style)<br />
	};<br />
	Can be used to filter the text itself, and get rid of stuff that is not right<br />
	* **fn** : (**content** : string, **foc** : bool) -> string<br />

* **MPositionOnFocus**<br />
	* **fn** : (**content** : string, **previous** : int) -> int<br />

* **MSelectionOnFocus**<br />
	* **fn** : (**content** : string, **previous** : int) -> int<br />

* **MEatKeyDown**<br />
	Style to determine should keyEvent be blocked or not for other components<br />
	See defEatKeyDown in material_textinput_state for example<br />
	* **fn** : (KeyEvent) -> bool<br />

* **MInputProcessKeyDown**<br />
	is key to be processed by input or not<br />
	* **fn** : (KeyEvent) -> bool<br />

