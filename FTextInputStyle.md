## Flow Wiki<br />

### **FTextInputStyle**<br />

* **CharacterStyle**<br />

* **FWordWrap**<br />
	* **wrap** : [Transform](Transform)\<bool\><br />

* **FMultiline**<br />
	* **multiline** : [Transform](Transform)\<bool\><br />

* **FInputType**<br />
	* **type** : [Transform](Transform)\<InputType\><br />

* **FAutoCompleteType**<br />
	* **type** : [Transform](Transform)\<ACType\><br />

* **FReadOnly**<br />
	* **readOnly** : [Transform](Transform)\<bool\><br />

* **FInputFilter**<br />
	* **fn** : (string) -> string<br />

* **FInputKeyFilter**<br />
	* **fn** : (**name** : string, **event** : KeyEvent) -> bool<br />

* **FMaxChars**<br />
	* **maxChars** : [Transform](Transform)\<int\><br />

* **FAutoAlign**<br />
	* **align** : [Transform](Transform)\<AutoAlignType\><br />

* **FFocus**<br />
	* **focus** : DynamicBehaviour\<bool\><br />

* **FPosition**<br />
	* **position** : DynamicBehaviour\<int\><br />

* **FSelection**<br />
	* **selection** : DynamicBehaviour\<int\><br />

* **FScrollInfo**<br />
	* **info** : DynamicBehaviour\<ScrollInfo\><br />

* **FCursorColor**<br />
	* **color** : [Transform](Transform)\<int\><br />

* **FCursorOpacity**<br />
	* **opacity** : [Transform](Transform)\<double\><br />

* **FCursorWidth**<br />
	* **width** : [Transform](Transform)\<double\><br />

* **FNumericStep**<br />
	* **step** : [Transform](Transform)\<double\><br />

* **ViewBounds**<br />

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


* **FCharacterStyle**<br />
	* **style** : [Transform](Transform)\<\[ CharacterStyle \]\><br />

* **InterlineSpacing**<br />

* **SetRTL**<br />

