## Flow Wiki<br />

### **MButtonState**<br />


* **[MouseOnDownAroundState](MouseOnDownAroundState)**<br />

* **MFocusEnabled**<br />
	Enable or disable shortcuts and keys for focus, theme changer and feedback snapshots.<br />

	* **enabled** - [Transform](Transform)\<bool\> <br />


* **MForceFocusEnabled**<br />
	Force focus enabled<br />

	* **enabled** - [Transform](Transform)\<bool\> <br />


* **MFocusOnPrevious**<br />
	Focus on previously focused item after focus is lost on current<br />



* **MShortcut**<br />
	Keyboard shortcut to active the button<br />

	* **shortcut** - string <br />


* **MShortcutKeyCodeComparison**<br />
	Compare shortcuts by keycode instead of utf-8 character.<br />



* **MShortcutPreventDefault**<br />
	Call preventDefault<br />



* **MDefaultShortcutEnabled**<br />
	Enable default enter/space apply shortcut<br />
	True by default<br />

	* **enabled** - [Transform](Transform)\<bool\> <br />


* **AccessRole**<br />

* **FAccessAttribute**<br />

	* **name** - string <br />
	* **value** - [Transform](Transform)\<string\> <br />


* **[MRippleStyle](MRippleStyle)**<br />

* **MFocusOnDown**<br />
	Set focus to true on mouse down inside<br />

	* **enabled** - ref bool <br />


* **MHighlightOnFocus**<br />
	Add highlight if focused, selected or hovered<br />

	* **enabled** - [Transform](Transform)\<bool\> <br />


* **MHighlightOnHover**<br />

	* **enabled** - [Transform](Transform)\<bool\> <br />


* **MHighlightOnSelect**<br />

	* **enabled** - [Transform](Transform)\<bool\> <br />


* **MCursorShape**<br />
	Shape of the cursor inside, disabled if MEnabled is disabled too<br />

	* **shape** - [Transform](Transform)\<CursorShape\> <br />


* **MClickEnabled**<br />
	Disable any mouse interaction without making component disabled<br />

	* **enabled** - [Transform](Transform)\<bool\> <br />


* **MHoverEnabled**<br />
	Disable hover<br />

	* **enabled** - [Transform](Transform)\<bool\> <br />


* **MShortcutFilter**<br />
	Function to decide if shortcut should be handled or not<br />

	* **filterFn** - (**focused** - bool, **keyEvent** - KeyEvent) -> bool <br />


* **MTooltipText**<br />
	Simple tooltip<br />

	* **text** - [Transform](Transform)\<string\> <br />


* **MFocused**<br />
	Shows is this component focused<br />
	Also allows to set focus<br />

	* **focused** - DynamicBehaviour\<bool\> <br />


* **MSelected**<br />

	* **selected** - DynamicBehaviour\<bool\> <br />


* **MActive**<br />

	* **active** - DynamicBehaviour\<bool\> <br />


* **MKeepFocusOnClickOut**<br />
	Keep focus on clicks outside this component<br />



* **IScriptBehaviour**<br />

	* **name** - string <br />
	* **beh** - DynamicBehaviour\<flow\> <br />
	* **type** - [IScriptRecordType](IScriptRecordType) <br />


* **IScriptId**<br />

	* **id** - string <br />


* **IScriptRecordingEnabled**<br />

	* **enabled** - [Transform](Transform)\<bool\> <br />


* **MFocusId**<br />
	Set MFocus id which acts also as taborder inside parent MFocusGroup<br />
	Components with same MFocusId inside same parent can cause problems<br />

	* **id** - [Transform](Transform)\<int\> <br />


* **MAddFocusGroup**<br />
	Wrap constructed MFocus and constructed content with MFocusGroup<br />

	* **add** - bool <br />


* **MAccessOneWayConnection**<br />

	* **focusedPopup** - bool <br />


* **MGetFocus**<br />
	Get contructed inside the component MFocus<br />

	* **getFn** - (MFocus) -> void <br />


* **MElevation**<br />
	Elevation on focus (8. by default)<br />

	* **elevation** - [Transform](Transform)\<double\> <br />


* **MFocusName**<br />

	* **name** - string <br />


* **MButtonTitle**<br />

	* **title** - [Transform](Transform)\<string\> <br />


* **MOnFocus**<br />
	Called when component gets or loses focus<br />

	* **onFocus** - (**focus** - bool) -> void <br />


