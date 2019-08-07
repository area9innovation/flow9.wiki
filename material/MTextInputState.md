## Flow Wiki<br />

### **MTextInputState**<br />


* **[MButtonState](MButtonState)**<br />

* **MHelperText**<br />
	Helper text displayed below the input<br />
	If persistent is false, helper text is hidden when there is no focus on the input<br />

	* **text** - [Transform](Transform)\<Maybe\<string\>\> <br />
	* **persistent** - bool <br />


* **TTextInputState**<br />

* **MInputError**<br />

	* **text** - [Transform](Transform)\<Maybe\<Pair\<string, bool\>\>\> <br />
	* **style** - \[[MInputErrorStyle](MInputErrorStyle)\] <br />


* **MInputShowPassword**<br />
	Adds showPassword icon, added by default to PasswordType input<br />

	* **show** - DynamicBehaviour\<bool\> <br />


* **MInputFilter**<br />
	Helper for error without content filtering<br />
	Also check passwordFilter and emailFilter in material_textinput_state.flow<br />
	MInputError(text : Transform<Maybe<string>>, style : [MInputErrorStyle]) -> MInputErrorFilter {<br />
		MInputErrorFilter(\c, __ -> Pair(c, fselect(text, FLift(\t -> eitherMap(t, \t0 -> Some(Pair(t0, false)), None())))), style)<br />
	};<br />
	Can be used to filter the text itself, and get rid of stuff that is not right<br />

	* **fn** - (**content** - string, **foc** - bool) -> string <br />


* **MPositionOnFocus**<br />

	* **fn** - (**content** - string, **previous** - int) -> int <br />


* **MSelectionOnFocus**<br />

	* **fn** - (**content** - string, **previous** - int) -> int <br />


* **MEatKeyDown**<br />
	Style to determine should keyEvent be blocked or not for other components<br />
	See defEatKeyDown in material_textinput_state for example<br />

	* **fn** - (KeyEvent) -> bool <br />


* **MInputProcessKeyDown**<br />
	is key to be processed by input or not<br />

	* **fn** - (KeyEvent) -> bool <br />


