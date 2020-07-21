## Flow Wiki<br />

### **MAutoCompleteStyle**<br />

* **[MTextInputStyle](MTextInputStyle)**<br />
	* **MWidth**<br />
		* **width** : double<br />

	* **MLabel**<br />
		Label in empty input<br />
		* **label** : string<br />

	* **[MThemeColor](MThemeColor)**<br />
		* **[MColor](MColor)**<br />
			https://www.google.com/design/spec/style/color.html#color-color-palette<br />
			To construct a color, use one of the functions below<br />
			* **color** : [MColorName](MColorName)<br />
			* **shade** : int<br />
			* **accent** : bool<br />

		* **MPrimaryColor**<br />

		* **MPrimaryVariantColor**<br />

		* **MSecondaryColor**<br />

		* **MSecondaryVariantColor**<br />

		* **MBackgroundColor**<br />

		* **MSurfaceColor**<br />

		* **MToolbarColor**<br />

		* **MErrorColor**<br />

		* **MOnPrimaryColor**<br />

		* **MOnSecondaryColor**<br />

		* **MOnBackgroundColor**<br />

		* **MOnSurfaceColor**<br />

		* **MOnToolbarColor**<br />

		* **MOnErrorColor**<br />

		* **MContrastingTextColor**<br />
			* **background** : [MThemeColor](MThemeColor)<br />

		* **MThemedColor**<br />
			* **light** : [MColor](MColor)<br />
			* **dark** : [MColor](MColor)<br />


* **TextInputType**<br />

* **AutoCompleteType**<br />

* **Multiline**<br />

	* **MMaxLines**<br />
		Sets height of the box if input is multiline<br />
		Calculates height by the content if lines parameter equals 0 or -1 (affects MTextInput only)<br />
		If lines parameter < -1, calculates height by the content but limits its height to abs(lines parameter) lines (no limits for MEllipsisText)<br />
		For example, with MMaxLines(-4) input height can grow from 1 up to 4 lines<br />
		* **lines** : int<br />

* **ReadOnly**<br />

* **MaxChars**<br />

	* **MShowMaxChars**<br />
		Hides max chars info below the input<br />
		* **show** : bool<br />

* **PasswordMode**<br />

* **WordWrap**<br />

* **AutoAlign**<br />

	* **MFloatingLabel**<br />
		Move the label above the input on focus<br />

	* **MDynamicSize**<br />
		Height of input changes corresponding to the floating label and error visibility.<br />

	* **MShowUnderline**<br />
		Show or hide line below input (Works with MTextInput and MAutoComplete)<br />
		* **show** : bool<br />

	* **MLeftIcon**<br />
		Left icon<br />
		See MShowLeftButton for action button<br />
		* **icon** : string<br />
		* **style** : \[ [MIconStyle](MIconStyle) \]<br />

	* **MShowLeftButton**<br />
		Show left button. Intended for MAutoComplete.<br />
		* **show** : bool<br />

	* **MLeftCustomButton**<br />
		Left button<br />
		* **closed** : [Material](Material)<br />
		* **open** : [Material](Material)<br />
		* **inputIndent** : double<br />

	* **MShowClearIcon**<br />
		Show clear icon on focus and/or on hover<br />
		* **onFocus** : bool<br />
		* **onHover** : bool<br />

	* **MShowDropDownArrow**<br />
		Dropdown arrow on the right<br />
		* **show** : bool<br />

	* **MShowEditIcon**<br />
		Show edit icon<br />
		* **enabled** : bool<br />

	* **MCustomTextStyle**<br />
		Custom size and color, use MCustomFont for custom fontfamilies and opacities.<br />
		* **style** : \[ [MTextStyle](MTextStyle) \]<br />

	* **MDynamicTextStyle**<br />
		* **style** : [Transform](Transform)\<\[ [MTextStyle](MTextStyle) \]\><br />

	* **MLabelTextStyle**<br />
		Text style of MLabel<br />
		* **style** : \[ [MTextStyle](MTextStyle) \]<br />

	* **MInputFontPadding**<br />
		Padding of the font inside input field<br />
		* **padding** : double<br />

	* **MCondensed**<br />
		Style for slimmer rows (height = 32 dp)<br />
		* **condensed** : bool<br />

	* **MFilterAction**<br />
		Action on enter or selecting of suggested result<br />
		* **action** : (string) -> void<br />

	* **MInputBorders**<br />
		Borders of the input box<br />
		textInput/smallEdit : (0., if (hasFloatingLabel) {if (condensed) 20. else 28.} else {if (condensed) 12. else 16.}, 0.,<br />
		if (condensed) 12. else 16.)<br />
		autocomplete : (8., if (hasFloatingLabel) {if (condensed) 20. else 28.} else {if (condensed) 12. else 16.}, 8.,<br />
		if (condensed) 12. else 16.)<br />
		* **start** : double<br />
		* **top** : double<br />
		* **end** : double<br />
		* **bottom** : double<br />

	* **MMaxHeight**<br />
		* **height** : double<br />

	* **MEditDialog**<br />
		Make input in dialog, added to MSmallEditDialog by default<br />

	* **MElevation**<br />
		Elevation on focus (8. by default)<br />
		* **elevation** : [Transform](Transform)\<double\><br />

	* **MInputBackgroundStyle**<br />
		Input background, empty for inputs without popups<br />
		* **normal** : \[ [TGraphicsStyle](TGraphicsStyle) \]<br />
		* **focused** : \[ [TGraphicsStyle](TGraphicsStyle) \]<br />

	* **MNativeInput**<br />
		Set useNativeInput to false for input field written using forms (true by default)<br />
		Intended only for cpp, in js can't recognize capslock state<br />
		Also you can set "nativeInputs" url parameter to 0<br />
		* **useNativeInput** : bool<br />

	* **MHaveBeenFocused**<br />
		Intended for using with MInputError only<br />
		* **focused** : DynamicBehaviour\<bool\><br />

	* **MUnderlineUnfocusedStyle**<br />
		Style of the disabled underline<br />
		* **style** : \[ GraphicsStyle \]<br />

	* **MNumericStep**<br />
		Sets step to increase/decrease value into numeric type textinput<br />
		* **step** : [Transform](Transform)\<double\><br />

	* **MIconSize**<br />
		Width and height of the icon<br />
		24px by default<br />
		* **size** : double<br />

	* **MIconButtonBorder**<br />
		Inner borders of the button<br />
		Half the size of the icon by default<br />
		* **border** : double<br />

	* **MTextInputScrollStyle**<br />
		scroll style when text is in preview mode<br />
		* **style** : \[ [MScrollStyle](MScrollStyle) \]<br />

	* **MFloatingLabelStyle**<br />
		* **style** : \[ [MTextStyle](MTextStyle) \]<br />

	* **MFilled**<br />

	* **MOutlined**<br />


* **MCompletionFn**<br />
	Material copy of TCompletionFn<br />
	Use fixed sizes for scroll to work properly<br />
	* **fn** : (**match** : SentenceMatch, **selected** : bool, **setWord** : (SentenceMatch) -> void) -> [Material](Material)<br />

* **TCompletionFn**<br />

* **MSentenceMatcher**<br />
	Custom sentence matching function<br />
	* **matcher** : (**sentences** : \[ string \]) -> SentenceMatcher<br />
	* **fn** : (**matcher** : SentenceMatcher, **input** : string, **maxHits** : int, **prefix** : bool, **exhaustive** : bool, **position** : int) -> \[ SentenceMatch \]<br />

* **MPreparedSentenceMatcher**<br />
	pre-built custom sentence matcher. When it is defined, the 'matcher' function of MSentenceMatcher is not used.<br />
	* **matcher** : [Transform](Transform)\<SentenceMatcher\><br />

* **MDictionary**<br />
	Dictionaries for auto completion<br />
	See dictionaries field comments in MAutoComplete above for more info<br />
	* **dictionaries** : \[ string \]<br />

* **MCurrentMatches**<br />
	Dictionary id, sentence id, sentence hit<br />
	* **fn** : (\[ Triple\<int, int, SentenceMatch\> \]) -> void<br />

* **TMatchedHandler**<br />

* **MShowAllOnEmpty**<br />
	Shows all the sentences when input is empty<br />
	(MMaxResults win over this, i.e., if it's not set, only first 10 sentences will be shown)<br />

* **MMaxResults**<br />
	Amount of suggested results (10 by default). -1 to remove limit<br />
	* **results** : int<br />

* **MAutoSelect**<br />
	Always select one of the possible results<br />

* **MIncludeSpaces**<br />
	Include spaces in autocompletition<br />
	False for multiline<br />
	* **includeSpaces** : bool<br />

* **MSuggestionsBackgroundStyle**<br />
	Background of the suggestions dropdown<br />
	* **style** : \[ [TGraphicsStyle](TGraphicsStyle) \]<br />

* **MTextInputOutOfPopup**<br />
	Do not put MTextInput into popup.<br />

* **MInputNoLeftBorder**<br />
	Set 0. to left border.<br />

* **MSuggestionsPlacement**<br />
	Defines suggestions area`s location.<br />
	  MTop/MBottom are strict ones.<br />
	  MTryTopFirst/MTryBottomFirst will relocate suggestions area in case of limited available space.<br />
	* **type** : [MSuggestionsPlacementType](MSuggestionsPlacementType)<br />

* **MSuggestionInLine**<br />
	Shows the best suggestion into input area. It may be approved by "enter"<br />
	* **showPopup** : bool<br />

* **MAutoCompleteStartSearch**<br />
	Shows suggestions only if content length >= minChars and wait milliseconds after last key event.<br />
	(0, 0) by default<br />
	* **minChars** : int<br />
	* **wait** : int<br />

* **MCustomPopup**<br />
	* **offsetX** : Maybe\<[Transform](Transform)\<double\>\><br />
	* **offsetY** : Maybe\<[Transform](Transform)\<double\>\><br />
	* **width** : Maybe\<[Transform](Transform)\<double\>\><br />

* **MAutoCompleteShowMoreButton**<br />

