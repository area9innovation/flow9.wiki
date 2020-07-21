## Flow Wiki<br />

### **Material**<br />

* **[MText](MText)**<br />
	[[/images/MText.png|MText]]<br />
	```
	MText("MText", [])
	```
	Text<br />
	* **text** : string<br />
	* **style** : \[ [MTextStyle](MTextStyle) \]<br />

* **[MIcon](MIcon)**<br />
	[[/images/MIcon.png|MIcon]]<br />
	```
	MIcon("home", [])
	```
	Exhaustive list here:<br />
	[Icon Font](https://github.com/google/material-design-icons/blob/master/iconfont/codepoints)<br />
	* **name** : string<br />
		Name of the icon from [Material Icons](https://material.io/resources/icons/) <br />
	* **style** : \[ [MIconStyle](MIconStyle) \]<br />

* **[MLetterIcon](MLetterIcon)**<br />
	[[/images/MLetterIcon.png|MLetterIcon]]<br />
	```
	MLetterIcon("M", [], [])
	```
	shows "99+" for value > 99<br />
	Best with single-letter text<br />
	* **text** : string<br />
	* **iconStyle** : \[ [MIconStyle](MIconStyle) \]<br />
	* **textStyle** : \[ [MTextStyle](MTextStyle) \]<br />

* **[MTextButton](MTextButton)**<br />
	[[/images/MTextButton.png|MTextButton]]<br />
	```
	MBaselineCols([
		MTextButton("MTEXTBUTTON", nop, [], []),
		MFixedX(8.0),
		MTextButton("MTEXTBUTTON", nop, [], [THovering(make(true))]),
		MFixedX(8.0),
		MTextButton("MTEXTBUTTON", nop, [MButtonRaised()], []),
		MFixedX(8.0),
		MTextButton("MTEXTBUTTON", nop, [MButtonRaised()], [THovering(make(true))])
	])
	```
	Buttons (see also under Icons)<br />
	[Material Guidelines | Buttons](https://material.io/design/components/buttons.html)<br />
	* **text** : string<br />
	* **onClick** : () -> void<br />
	* **style** : \[ [MTextButtonStyle](MTextButtonStyle) \]<br />
	* **state** : \[ [MButtonState](MButtonState) \]<br />

* **[MTextClickable](MTextClickable)**<br />
	[[/images/MTextClickable.png|MTextClickable]]<br />
	```
	MBaselineCols([
		MTextClickable("MTextClickable", nop, [], []),
		MFixedX(8.0),
		MTextClickable("MTextClickable", nop, [], [THovering(make(true))])
	])
	```
	* **text** : string<br />
	* **onClick** : () -> void<br />
	* **style** : \[ [MClickableTextStyle](MClickableTextStyle) \]<br />
	* **state** : \[ [MButtonState](MButtonState) \]<br />

* **[MIconButton](MIconButton)**<br />
	[[/images/MIconButton.png|MIconButton]]<br />
	```
	MBaselineCols([
		MTextClickable("MTextClickable", nop, [], []),
		MFixedX(8.0),
		MTextClickable("MTextClickable", nop, [], [THovering(make(true))])
	])
	```
	MIconButton by default has borders that are half of its size, to override this use MIconButtonBorder.<br />
	* **name** : string<br />
		Name of the icon from [Material Icons](https://material.io/resources/icons/) <br />
	* **onClick** : () -> void<br />
	* **style** : \[ [MIconButtonStyle](MIconButtonStyle) \]<br />
	* **state** : \[ [MButtonState](MButtonState) \]<br />

* **[MFloatingButton](MFloatingButton)**<br />
	[[/images/MFloatingButton.png|MFloatingButton]]<br />
	```
	MBaselineCols([
		MFloatingButton("home", [], []),
		MFixedX(8.0),
		MFloatingButton("home", [], [TPressed(make(true))]),
	])
	```
	[Material Guidelines | Floating Action Button](https://material.io/design/components/buttons-floating-action-button.html)<br />
	* **icon** : string<br />
	* **style** : \[ [MFabStyle](MFabStyle) \]<br />
	* **state** : \[ [MButtonState](MButtonState) \]<br />

* **[MBackground](MBackground)**<br />
	[[/images/MBackground.png|MBackground]]<br />
	```
	MBackground(8, contentMaterial)
	```
	MGrey(300) by default<br />
	Low-level, Tropic-like<br />
	Draws a white or dark background for the content with a margin, with a shadow according to the depth<br />
	* **depth** : int<br />
	* **m** : [Material](Material)<br />

* **[MList](MList)**<br />
	[[/images/MList.png|MList]]<br />
	```
	MList(
		[
			MSingleLine("MSingleLine", []),
			MDoubleLine("MDoubleLine", "MDoubleLine", [THovering(make(true))]),
			MTripleLine("MTripleLine", "MTripleLine\nMTripleLine", []),
		],
		[],
		[]
	)
	```
	Lists, dropdown, tables<br />
	[Material Guidelines | Lists](https://material.io/design/components/lists.html)<br />
	* **lines** : \[ [MListLine](MListLine) \]<br />
	* **style** : \[ [MListStyle](MListStyle) \]<br />
	* **state** : \[ [MListState](MListState) \]<br />

* **[MDropDown](MDropDown)**<br />
	[[/images/MDropDown.png|MDropDown]]<br />
	```
	MDropDown(
		make(0),
		"nonSpecified",
		[
			"First item",
			"Second item"
			"Third item"
		],
		[]
	)
	```
	The non-specified string is used when the current item is outside the range of items<br />
	Link is deprecated. TODO: add appropriate doc link here.<br />
	[Material Guidelines | Dropdown Buttons](https://material.io/archive/guidelines/components/buttons.html#buttons-dropdown-buttons)<br />
	* **current** : DynamicBehaviour\<int\><br />
	* **nonSpecified** : string<br />
	* **items** : \[ string \]<br />
	* **style** : \[ [MDropDownStyle](MDropDownStyle) \]<br />

* **[MMultiSelectDropDown](MMultiSelectDropDown)**<br />
	[[/images/MMultiSelectDropDown.png|MMultiSelectDropDown]]<br />
	```
	MMultiSelectDropDown(
		make([0, 1]),
		[
			"First item",
			"Second item"
			"Third item"
		],
		[]
	)
	```
	* **selected** : DynamicBehaviour\<\[ int \]\><br />
	* **items** : \[ string \]<br />
	* **style** : \[ [MMultiSelectDropDownStyle](MMultiSelectDropDownStyle) \]<br />

* **[MDatePicker](MDatePicker)**<br />
	[[/images/MDatePicker.png|MDatePicker]]<br />
	```
	MDatePicker(make(stamp2date(timestamp())), [])
	```
	Time and date picker<br />
	[Material Guidelines | Pickers](https://material.io/design/components/pickers.html)<br />
	* **date** : DynamicBehaviour\<Date\><br />
	* **style** : \[ [MDatePickerStyle](MDatePickerStyle) \]<br />

* **[MTimePicker](MTimePicker)**<br />
	[[/images/MTimePicker.png|MTimePicker]]<br />
	```
	MTimePicker(make(stamp2time(timestamp())), [])
	```
	[Material Guidelines | Pickers](https://material.io/design/components/pickers.html)<br />
	Only handles the time part of the time, on update sets seconds to 0<br />
	* **time** : DynamicBehaviour\<Time\><br />
	* **style** : \[ [MTimePickerStyle](MTimePickerStyle) \]<br />

* **[MColorPicker](MColorPicker)**<br />
	[[/images/MColorPicker.png|MColorPicker]]<br />
	```
	MColorPicker(make(MPurpleA(700)), [])
	```
	* **color** : DynamicBehaviour\<[MColor](MColor)\><br />
	* **style** : \[ [MColorPickerStyle](MColorPickerStyle) \]<br />

* **[MColorPickerMultiSelect](MColorPickerMultiSelect)**<br />
	[[/images/MColorPickerMultiSelect.png|MColorPickerMultiSelect]]<br />
	```
	MColorPickerMultiSelect(make(buildSet([MPurpleA(700), MRed(500)])), [])
	```
	* **colors** : DynamicBehaviour\<Set\<[MColor](MColor)\>\><br />
	* **style** : \[ [MColorPickerMultiSelectStyle](MColorPickerMultiSelectStyle) \]<br />

* **[MAvatar](MAvatar)**<br />
	[[/images/MAvatar.png|MAvatar]]<br />
	```
	MAvatar("images/avatar.png", [])
	```
	Picture centered and resized to fit circle (18 dp radius by default)<br />
	* **imageurl** : string<br />
	* **style** : \[ [MAvatarStyle](MAvatarStyle) \]<br />

* **[MProgressBar](MProgressBar)**<br />
	[[/images/MProgressBar.png|MProgressBar]]<br />
	```
	MProgressBar([])
	```
	[Material Guidelines | Linear Progress Indicators](https://material.io/design/components/progress-indicators.html#linear-progress-indicators)<br />
	indeterminate<br />
	* **style** : \[ [MProgressBarStyle](MProgressBarStyle) \]<br />

* **[MProgressCircle](MProgressCircle)**<br />
	[[/images/MProgressCircle.png|MProgressCircle]]<br />
	```
	MProgressCircle([])
	```
	[Material Guidelines | Circular Progress Indicators](https://material.io/design/components/progress-indicators.html#circular-progress-indicators)<br />
	* **style** : \[ [MProgressCircleStyle](MProgressCircleStyle) \]<br />

* **[MProgressBarDeterm](MProgressBarDeterm)**<br />
	[[/images/MProgressBarDeterm.png|MProgressBarDeterm]]<br />
	```
	MProgressBarDeterm(make(0.5), [])
	```
	determinate, percent should grow from 0.0 to 1.0<br />
	If size.width < 0, fill x. If size.height < 0, use default height.<br />
	* **percent** : [Transform](Transform)\<double\><br />
	* **style** : \[ [MProgressBarStyle](MProgressBarStyle) \]<br />

* **[MProgressCircleDeterm](MProgressCircleDeterm)**<br />
	[[/images/MProgressCircleDeterm.png|MProgressCircleDeterm]]<br />
	```
	MProgressCircleDeterm(make(0.5), [])
	```
	* **percent** : [Transform](Transform)\<double\><br />
	* **style** : \[ [MProgressCircleStyle](MProgressCircleStyle) \]<br />

* **[MRipple](MRipple)**<br />
	TODO: Describe what this is<br />
	* **m** : [Material](Material)<br />

* **[MRippleCircle](MRippleCircle)**<br />
	* **m** : [Material](Material)<br />

* **[MSeparator](MSeparator)**<br />
	[[/images/MSeparator.png|MSeparator]]<br />
	```
	MSeparator(true)
	```
	1dp separator<br />
	[Material Guidelines | Dividers](https://material.io/design/components/dividers.html)<br />
	* **horizontal** : bool<br />

* **[MSeparatorSize](MSeparatorSize)**<br />
	[[/images/MSeparatorSize.png|MSeparatorSize]]<br />
	```
	MSeparatorSize(true, 4.0)
	```
	* **horizontal** : bool<br />
	* **minSize** : double<br />

* **[MBaselineCols](MBaselineCols)**<br />
	[[/images/MBaselineCols.png|MBaselineCols]]<br />
	```
	MBaselineCols([contentMaterial, contentMaterial2])
	```
	* **m** : \[ [Material](Material) \]<br />

* **[MBaselineLines](MBaselineLines)**<br />
	[[/images/MBaselineLines.png|MBaselineLines]]<br />
	```
	MGrid([[contentMaterial, contentMaterial2], [contentMaterial2, contentMaterial]])
	```
	* **m** : \[ [Material](Material) \]<br />

* **[MGrid](MGrid)**<br />
	* **m** : \[\[ [Material](Material) \]\]<br />

* **[MLines](MLines)**<br />
	[[/images/MLines.png|MLines]]<br />
	```
	MLines([contentMaterial, contentMaterial2])
	```
	* **m** : \[ [Material](Material) \]<br />

* **[MCols](MCols)**<br />
	[[/images/MCols.png|MCols]]<br />
	```
	MCols([contentMaterial, contentMaterial2])
	```
	* **m** : \[ [Material](Material) \]<br />

* **[MGroup](MGroup)**<br />
	[[/images/MGroup.png|MGroup]]<br />
	```
	MGroup([contentMaterial2, contentMaterial])
	```
	* **m** : \[ [Material](Material) \]<br />

* **[MLines2](MLines2)**<br />
	* **m1** : [Material](Material)<br />
	* **m2** : [Material](Material)<br />

* **[MCols2](MCols2)**<br />
	* **m1** : [Material](Material)<br />
	* **m2** : [Material](Material)<br />

* **[MGroup2](MGroup2)**<br />
	* **m1** : [Material](Material)<br />
	* **m2** : [Material](Material)<br />

* **[MBaselineCols2](MBaselineCols2)**<br />
	* **m1** : [Material](Material)<br />
	* **m2** : [Material](Material)<br />

* **[MBaselineLines2](MBaselineLines2)**<br />
	* **m1** : [Material](Material)<br />
	* **m2** : [Material](Material)<br />

* **[MMinimumGroup2](MMinimumGroup2)**<br />
	* **m1** : [Material](Material)<br />
	* **m2** : [Material](Material)<br />

* **[MSubtractGroup2](MSubtractGroup2)**<br />
	* **m1** : [Material](Material)<br />
	* **m2** : [Material](Material)<br />

* **[MBaselineOffset](MBaselineOffset)**<br />
	* **offset** : [Transform](Transform)\<double\><br />
	* **m** : [Material](Material)<br />

* **[MBorder](MBorder)**<br />
	* **left** : double<br />
	* **top** : double<br />
	* **right** : double<br />
	* **bottom** : double<br />
	* **m** : [Material](Material)<br />

* **[MLet](MLet)**<br />
	* **name** : string<br />
	* **value** : [Material](Material)<br />
	* **scope** : [Material](Material)<br />

* **[MLetMany](MLetMany)**<br />
	* **items** : \[ Pair\<string, [Material](Material)\> \]<br />
	* **scope** : [Material](Material)<br />

* **[MLetAvailable](MLetAvailable)**<br />
	* **name** : string<br />
	* **scope** : [Material](Material)<br />

* **[MAvailable](MAvailable)**<br />
	* **box** : [Material](Material)<br />
	* **avail** : [Material](Material)<br />

* **[MAlpha](MAlpha)**<br />
	See also MAvailable* helpers into material_gui.flow<br />
	* **alpha** : [Transform](Transform)\<double\><br />
	* **m** : [Material](Material)<br />

* **[MCrop](MCrop)**<br />
	* **topleft** : [Transform](Transform)\<Point\><br />
	* **widthHeight** : [Transform](Transform)\<WidthHeight\><br />
	* **m** : [Material](Material)<br />

* **[MCropSize](MCropSize)**<br />
	* **s** : [Material](Material)<br />
	* **m** : [Material](Material)<br />

* **[MVisible](MVisible)**<br />
	Preserves the size when invisible<br />
	* **value** : [Transform](Transform)\<bool\><br />
	* **m** : [Material](Material)<br />

* **[MShow](MShow)**<br />
	Destroys and reconstructs, and is 0 size when invisible<br />
	* **show** : [Transform](Transform)\<bool\><br />
	* **m** : [Material](Material)<br />

* **[MIf](MIf)**<br />
	* **condition** : [Transform](Transform)\<bool\><br />
	* **then** : [Material](Material)<br />
	* **elset** : [Material](Material)<br />

* **[MIfPreRender](MIfPreRender)**<br />
	Workaround for MIf to prerender inner stuff, use only in special cases<br />
	* **condition** : [Transform](Transform)\<bool\><br />
	* **then** : [Material](Material)<br />
	* **elset** : [Material](Material)<br />
	* **sameSize** : bool<br />

* **[MIfLazy](MIfLazy)**<br />
	Be careful, f is called 2 times as a maximum, results of these calls are cached.<br />
	Check out tests/test_mif_lazy.flow for illustration.<br />
	* **condition** : [Transform](Transform)\<bool\><br />
	* **f** : (bool) -> [Material](Material)<br />

* **[MInteractive](MInteractive)**<br />
	* **interactivity** : \[ [TInteractivity](TInteractivity) \]<br />
	* **form** : [Material](Material)<br />

* **[MCursor](MCursor)**<br />
	* **kind** : CursorShape2<br />
	* **m** : [Material](Material)<br />

* **[MConstruct](MConstruct)**<br />
	* **constructors** : \[ () -> () -> void \]<br />
	* **m** : [Material](Material)<br />

* **[MCreate2](MCreate2)**<br />
	* **current** : ref [Material](Material)<br />
	* **fn** : () -> [Material](Material)<br />

* **[MDispose](MDispose)**<br />
	* **disposers** : \[ () -> void \]<br />
	* **m** : [Material](Material)<br />

* **[MTranslate](MTranslate)**<br />
	* **point** : [Transform](Transform)\<Point\><br />
	* **form** : [Material](Material)<br />

* **[MRotate](MRotate)**<br />
	* **degree** : [Transform](Transform)\<double\><br />
	* **mat** : [Material](Material)<br />

* **[MAttach](MAttach)**<br />
	* **ghost** : [Material](Material)<br />
	* **fn** : (TFormMetrics) -> [Material](Material)<br />

* **[MFixSize](MFixSize)**<br />
	Overrides logical size (doesn't effect display!). Use only in specific cases<br />
	* **m** : [Material](Material)<br />
	* **size** : [Material](Material)<br />

* **[MCenter](MCenter)**<br />
	* **m** : [Material](Material)<br />

* **[MCenterIn](MCenterIn)**<br />
	* **m** : [Material](Material)<br />
	* **box** : [Material](Material)<br />

* **[MCenterX](MCenterX)**<br />
	* **m** : [Material](Material)<br />

* **[MCenterY](MCenterY)**<br />
	* **m** : [Material](Material)<br />

* **[MCenterXIn](MCenterXIn)**<br />
	* **m** : [Material](Material)<br />
	* **box** : [Material](Material)<br />

* **[MCenterYIn](MCenterYIn)**<br />
	* **m** : [Material](Material)<br />
	* **box** : [Material](Material)<br />

* **[MCase](MCase)**<br />
	Render content which depends on available area.<br />
	Not very convenient in this signature, only use if you know what you're doing.<br />
	* **sizes** : \[ [Material](Material) \]<br />
	* **m** : \[ [Material](Material) \]<br />

* **[MScroll](MScroll)**<br />
	* **content** : [Material](Material)<br />
	* **box** : [Material](Material)<br />
	* **style** : \[ [MScrollStyle](MScrollStyle) \]<br />

* **[MChart](MChart)**<br />
	Line Chart<br />
	[Google Charts | Line Chart](https://developers.google.com/chart/interactive/docs/gallery/linechart)<br />
	Heigth of the chart is calculated without title and subtitle height<br />
	Width of the chart is calculated with width of the legend which is 1/4 of the chart width<br />
	* **data** : MChartData<br />
	* **style** : \[ [MChartStyle](MChartStyle) \]<br />

* **[MDynamicChart](MDynamicChart)**<br />
	* **columns** : [Transform](Transform)\<\[ [MChartColumn](MChartColumn) \]\><br />
	* **rows** : [Transform](Transform)\<\[ MChartRow \]\><br />
	* **style** : \[ [MDynamicChartStyle](MDynamicChartStyle) \]<br />

* **[MCheckBox](MCheckBox)**<br />
	Switches, check boxes, sliders, text input<br />
	Use MText with MBody style for normal text<br />
	[Material Guidelines | Checkboxes](https://material.io/design/components/selection-controls.html#checkboxes)<br />
	* **caption** : [Material](Material)<br />
	* **value** : DynamicBehaviour\<bool\><br />
	* **style** : \[ [MCheckableStyle](MCheckableStyle) \]<br />

* **[MRadio](MRadio)**<br />
	[Material Guidelines | Radio Buttons](https://material.io/design/components/selection-controls.html#radio-buttons)<br />
	use MRadios to create a group of MRadio at once<br />
	* **caption** : [Material](Material)<br />
	* **thisValue** : int<br />
	* **activeValue** : DynamicBehaviour\<int\><br />
	* **style** : \[ [MCheckableStyle](MCheckableStyle) \]<br />

* **[MSlider](MSlider)**<br />
	[Material Guidelines | Sliders](https://material.io/design/components/sliders.html)<br />
	Value is within 0.0 - 1.0 by default<br />
	MWidth defines width of the slider itself, regardless of borders or icons. To define width of whole MSlider, wrap it into MAvailableWidth.<br />
	* **value** : DynamicBehaviour\<double\><br />
	* **style** : \[ [MSliderStyle](MSliderStyle) \]<br />

* **[MSwitchControl](MSwitchControl)**<br />
	[Material Guidelines | Switches](https://material.io/design/components/selection-controls.html#switches)<br />
	* **value** : DynamicBehaviour\<bool\><br />
	* **style** : \[ [MSwitchControlStyle](MSwitchControlStyle) \]<br />

* **[MIconToggle](MIconToggle)**<br />
	[Material Guidelines | Toggle Button](https://material.io/design/components/buttons.html#toggle-button)<br />
	* **icon** : string<br />
	* **style** : \[ [MToggleStyle](MToggleStyle) \]<br />
	* **state** : \[ [MToggleState](MToggleState) \]<br />

* **[MMutable](MMutable)**<br />
	* **m** : [Transform](Transform)\<[Material](Material)\><br />

* **[MTooltip](MTooltip)**<br />
	Tooltip, progress, misc<br />
	[Material Guidelines | Tooltips](https://material.io/design/components/tooltips.html)<br />
	* **box** : [Material](Material)<br />
	* **tooltip** : [Material](Material)<br />
		Content of the popup<br />
	* **style** : \[ [MTooltipStyle](MTooltipStyle) \]<br />

* **[MToolbar](MToolbar)**<br />
	[Material Guidelines | App Bars: Top](https://material.io/design/components/app-bars-top.html)<br />
	You can add FAB to toolbar just passing it to style. Size of the toolbar stays same.<br />
	You can extend size of the toolbar or change its content by passing your Material to MToolbarContent.<br />
	* **expander** : DynamicBehaviour\<bool\><br />
	* **title** : [Material](Material)<br />
	* **right** : \[ [Material](Material) \]<br />
	* **style** : \[ [MToolbarStyle](MToolbarStyle) \]<br />

* **[MAppStructure](MAppStructure)**<br />
	Inspects animation progress<br />
	Application structure<br />
	[Material Guidelines | UI Regions](https://material.io/design/layout/responsive-layout-grid.html#ui-regions)<br />
	* **parts** : \[ [MLayoutPart](MLayoutPart) \]<br />
	* **style** : \[ [MAppStyle](MAppStyle) \]<br />

* **[MSideNav](MSideNav)**<br />
	Helper for a common kind of left-hand side nav bar<br />
	* **head** : [MSNHead](MSNHead)<br />
	* **list** : [Material](Material)<br />
	* **expander** : [Transform](Transform)\<bool\><br />
	* **style** : \[ [MSideNavStyle](MSideNavStyle) \]<br />

* **[MCard](MCard)**<br />
	Cards<br />
	[Material Guidelines | Cards](https://material.io/design/components/cards.html)<br />
	* **blocks** : \[ [MCardBlock](MCardBlock) \]<br />
	* **style** : \[ [MCardStyle](MCardStyle) \]<br />
	* **state** : \[ [MButtonState](MButtonState) \]<br />

* **[MExpander](MExpander)**<br />
	Displays the header. When expanded, displays the details<br />
	Link is deprecated. TODO: add appropriate doc link here.<br />
	[Material Guidelines | Expansion Panels](https://material.io/archive/guidelines/components/expansion-panels.html)<br />
	* **header** : [Material](Material)<br />
	* **details** : () -> [Material](Material)<br />
	* **expander** : DynamicBehaviour\<bool\><br />
	* **style** : \[ [MExpanderStyle](MExpanderStyle) \]<br />

* **[MAnimatedExpander](MAnimatedExpander)**<br />
	* **content** : [Material](Material)<br />
	* **expanded** : [Transform](Transform)\<bool\><br />
	* **style** : \[ [MAnimatedExpanderStyle](MAnimatedExpanderStyle) \]<br />

* **[MMenu](MMenu)**<br />
	Menu<br />
	[Material Guidelines | Menus](https://material.io/design/components/menus.html)<br />
	When button is MTextButton or MIconButton MOpenMenu is created automatically, in other cases<br />
	you should handle menu opening yourself.<br />
	You can handle onClick actions from whole menu with item id as parameter using MOnListClick or<br />
	separately for each menu item using MOnClick. Same goes for MSubMenu.<br />
	* **button** : [Material](Material)<br />
	* **items** : \[ [MMenuLine](MMenuLine) \]<br />
	* **style** : \[ [MMenuStyle](MMenuStyle) \]<br />

* **[MDynamicMenu](MDynamicMenu)**<br />
	* **button** : [Material](Material)<br />
	* **items** : [Transform](Transform)\<\[ [MMenuLine](MMenuLine) \]\><br />
	* **style** : \[ [MMenuStyle](MMenuStyle) \]<br />

* **[MDropDownMenu](MDropDownMenu)**<br />
	Helper for dropdown like MMenu<br />
	[Material Guidelines | Dropdown Menu](https://material.io/design/components/menus.html#dropdown-menu)<br />
	* **items** : \[ [MDropDownMenuLine](MDropDownMenuLine) \]<br />
	* **current** : DynamicBehaviour\<int\><br />
	* **style** : \[ [MDropDownMenuStyle](MDropDownMenuStyle) \]<br />

* **[MMenuPanel](MMenuPanel)**<br />
	Menu panel that takes full width.<br />
	* **items** : \[ [Material](Material) \]<br />
	* **style** : \[ [MMenuPanelStyle](MMenuPanelStyle) \]<br />

* **[MGridList](MGridList)**<br />
	Grid List<br />
	[Material Guidelines | Image Lists](https://material.io/design/components/image-lists.html)<br />
	A grid list consists of a repeated pattern of cells arrayed in a vertical and horizontal layout.<br />
	Grid lists are best used on similar data types. They help improve the visual comprehension of the content they contain.<br />
	* **cells** : [Transform](Transform)\<\[ MGridListCell \]\><br />
	* **style** : \[ [MGridListStyle](MGridListStyle) \]<br />

* **[MFlexibleGrid](MFlexibleGrid)**<br />
	* **items** : [Transform](Transform)\<\[ [Material](Material) \]\><br />
	* **style** : \[ [MFlexibleGridStyle](MFlexibleGridStyle) \]<br />

* **[MDynamicGrid](MDynamicGrid)**<br />
	* **items** : [Transform](Transform)\<\[ [Material](Material) \]\><br />
	* **style** : \[ [MDynamicGridStyle](MDynamicGridStyle) \]<br />

* **[MRecyclerGrid](MRecyclerGrid)**<br />
	Arranges items as grid inside scroll view while rendering only elements visible inside view box<br />
	Scroll view takes up whole available space<br />
	* **items** : [Transform](Transform)\<\[\[ [Material](Material) \]\]\><br />
	* **style** : \[ [MRecyclerGridStyle](MRecyclerGridStyle) \]<br />

* **[MTree](MTree)**<br />
	Replaces 'fn' with function that allows to scroll to an item on the specific row and column<br />
	* **children** : [Transform](Transform)\<\[ MTreeNode\<?\> \]\><br />
	* **style** : \[ [MTreeStyle](MTreeStyle) \]<br />

* **[MEllipsis](MEllipsis)**<br />
	* **full** : [Material](Material)<br />
	* **size** : [Material](Material)<br />
	* **style** : \[ [MEllipsisStyle](MEllipsisStyle) \]<br />

* **[MEllipsisText](MEllipsisText)**<br />
	Displays the given text in the available area<br />
	* **text** : string<br />
	* **style** : \[ [MEllipsisTextStyle](MEllipsisTextStyle) \]<br />

* **[MSplitter](MSplitter)**<br />
	StartAlign() by default<br />
	Splitter<br />
	[Material Guidelines | Android Split-screen](https://material.io/design/platform-guidance/android-split-screen.html)<br />
	* **m1** : [Material](Material)<br />
	* **m2** : [Material](Material)<br />
	* **size** : [Material](Material)<br />
	* **style** : \[ [MSplitterStyle](MSplitterStyle) \]<br />

* **[MShadow](MShadow)**<br />
	Please provide these in ascending of width order, and all shorter than MEllipsisText.text.<br />
	Adds a shadow to reflect the z-order as specified in<br />
	[Material Guidelines | Elevation](https://material.io/design/environment/elevation.html)<br />
	z is between 0.0 (no shade) to 24.0<br />
	* **z** : [Transform](Transform)\<double\><br />
	* **m** : [Material](Material)<br />

* **[MShadowShape](MShadowShape)**<br />
	* **z** : [Transform](Transform)\<double\><br />
	* **m** : [Material](Material)<br />
	* **shape** : [ShadowShape](ShadowShape)<br />

* **[MZoom](MZoom)**<br />
	* **content** : [Material](Material)<br />
	* **container** : [Material](Material)<br />
	* **keepAspect** : bool<br />

* **[MZoomToFill](MZoomToFill)**<br />
	* **content** : [Material](Material)<br />
	* **container** : [Material](Material)<br />
	* **crop** : bool<br />

* **[MScale](MScale)**<br />
	* **factor** : [Transform](Transform)\<Factor\><br />
	* **m** : [Material](Material)<br />

* **[MDebug](MDebug)**<br />
	Draws rectangles : actual size - given color, minimum size - blue, maximum size - green, available space from parent - red, baseline - black line<br />
	For special cases see MDebug* into material_gui.flow<br />
	* **c** : int<br />
	* **box** : [Material](Material)<br />

* **[MSize](MSize)**<br />
	Deprecated. Use MFixSize instead of MSize.<br />
	* **size** : [Material](Material)<br />
	* **m** : [Material](Material)<br />

* **[MSizeOf](MSizeOf)**<br />
	* **m** : [Material](Material)<br />

* **[MMovable](MMovable)**<br />
	* **target** : [Material](Material)<br />
	* **movableArea** : [Material](Material)<br />
	* **style** : \[ [MMovableStyle](MMovableStyle) \]<br />

* **[MResizable](MResizable)**<br />
	Scales to available area for WidthHeight(-1., -1.)<br />
	* **content** : [Material](Material)<br />
	* **style** : \[ [MResizableStyle](MResizableStyle) \]<br />

* **[MDraggable](MDraggable)**<br />
	Use MDragDrop instead of MDraggable and MDropSpot<br />
	MDraggable and MDropSpot are left here for backward compatibility<br />
	* **id** : int<br />
	* **stationary** : [Material](Material)<br />
	* **style** : \[ [MDragStyle](MDragStyle) \]<br />

* **[MDropSpot](MDropSpot)**<br />
	* **onHover** : DynamicBehaviour\<int\><br />
	* **onDrop** : DynamicBehaviour\<int\><br />
	* **dropTropic** : [Material](Material)<br />

* **[MDropSpot2](MDropSpot2)**<br />
	* **onHover** : DynamicBehaviour\<int\><br />
	* **onDrop** : DynamicBehaviour\<int\><br />
	* **dropTropic** : [Material](Material)<br />
	* **handle** : bool<br />

* **[MNavigation](MNavigation)**<br />
	* **list** : \[ [MNavigationM](MNavigationM) \]<br />
	* **style** : \[ [MNavigationStyle](MNavigationStyle) \]<br />

* **[MImageMap](MImageMap)**<br />
	Similar to HTML imagemap: Polygons defining areas. Click to change to the current one<br />
	* **picture** : [Tropic](Tropic)<br />
	* **areas** : \[ MArea \]<br />
	* **current** : DynamicBehaviour\<int\><br />
	* **style** : \[ [MImageMapStyle](MImageMapStyle) \]<br />

* **[MMask](MMask)**<br />
	* **content** : [Material](Material)<br />
	* **mask** : [Material](Material)<br />

* **[MPicture](MPicture)**<br />
	* **picURL** : string<br />
	* **style** : \[ [MPictureStyle](MPictureStyle) \]<br />

* **[MExplicitTheme](MExplicitTheme)**<br />
	Set a specific theme for the target<br />
	* **target** : [Material](Material)<br />
	* **light** : [Transform](Transform)\<bool\><br />
	* **state** : \[ [MComponentGroupState](MComponentGroupState) \]<br />

* **[MChip](MChip)**<br />
	Chips<br />
	[Material Guidelines | Chips](https://material.io/design/components/chips.html)<br />
	* **title** : string<br />
	* **style** : \[ [MChipStyle](MChipStyle) \]<br />

* **[MScaleAvailable](MScaleAvailable)**<br />
	Scales available space<br />
	* **factor** : [Transform](Transform)\<Factor\><br />
	* **m** : [Material](Material)<br />

* **[MShift](MShift)**<br />
	* **m** : [Material](Material)<br />
	* **distance** : [Material](Material)<br />

* **[MComponentGroup](MComponentGroup)**<br />
	* **content** : [Material](Material)<br />
	* **state** : \[ [MComponentGroupState](MComponentGroupState) \]<br />

* **[MComponentGroupMutable](MComponentGroupMutable)**<br />
	* **content** : [Transform](Transform)\<[Material](Material)\><br />
	* **state** : \[ [MComponentGroupState](MComponentGroupState) \]<br />

* **[MDynamicList](MDynamicList)**<br />
	* **items** : [Transform](Transform)\<\[ [MListLine](MListLine) \]\><br />
	* **style** : \[ [MDynamicListStyle](MDynamicListStyle) \]<br />
	* **state** : \[ [MDynamicListState](MDynamicListState) \]<br />

* **[MDynamicTabs](MDynamicTabs)**<br />
	Tabs<br />
	[Material Guidelines | Tabs](https://material.io/design/components/tabs.html)<br />
	Tabs enable content organization at a high level, such as switching between views, data sets, or functional aspects of an app.<br />
	Present tabs as a single row above their associated content. Tab labels should succinctly describe the content within.<br />
	Because swipe gestures are used for navigating between tabs, don't pair tabs with content that also supports swiping.<br />
	* **tabs** : [Transform](Transform)\<\[ MTab \]\><br />
	* **selected** : DynamicBehaviour\<int\><br />
		Id of the currently selected tab<br />
	* **style** : \[ [MTabsStyle](MTabsStyle) \]<br />

* **[MFullWindow](MFullWindow)**<br />
	* **fw** : DynamicBehaviour\<bool\><br />
	* **m** : [Material](Material)<br />

* **[MFullScreen](MFullScreen)**<br />
	* **fs** : DynamicBehaviour\<bool\><br />
	* **m** : [Material](Material)<br />

* **[MSwipe](MSwipe)**<br />
	* **content** : [Material](Material)<br />
	* **state** : \[ [MSwipeState](MSwipeState) \]<br />

* **[MGetManager](MGetManager)**<br />
	* **fn** : (MaterialManager) -> [Material](Material)<br />

* **[MGetFocusGroup](MGetFocusGroup)**<br />
	* **fn** : (MFocusGroup) -> [Material](Material)<br />

* **[MGetMaterial2Tropic](MGetMaterial2Tropic)**<br />
	* **fn** : (([Material](Material), MFocusGroup) -> [Tropic](Tropic)) -> [Material](Material)<br />

* **[MAccess](MAccess)**<br />
	* **prop** : \[ [FAccessProperty](FAccessProperty) \]<br />
	* **m** : [Material](Material)<br />

* **[MPositionScale](MPositionScale)**<br />
	* **positionScale** : DynamicBehaviour\<PositionScale\><br />
	* **m** : [Material](Material)<br />

* **[MRealHTML](MRealHTML)**<br />
	* **url** : string<br />
	* **wh** : [Transform](Transform)\<WidthHeight\><br />
	* **style** : \[ RealHTMLStyle \]<br />

* **[MVideoPlayer](MVideoPlayer)**<br />
	Supports YouTube and Vimeo links (creates iframe instead of video)<br />
	* **filename** : string<br />
	* **wh** : [Transform](Transform)\<WidthHeight\><br />
	* **style** : \[ [MVideoPlayerStyle](MVideoPlayerStyle) \]<br />

* **[MFilter](MFilter)**<br />
	* **filters** : \[ Filters \]<br />
	* **m** : [Material](Material)<br />

* **[MGraphics](MGraphics)**<br />
	* **shape** : [Transform](Transform)\<[GShape](GShape)\><br />
	* **style** : [Transform](Transform)\<\[ [TGraphicsStyle](TGraphicsStyle) \]\><br />

* **[MBottomNav](MBottomNav)**<br />
	Bottom Navigation<br />
	[Material Guidelines | Bottom Navigation](https://material.io/design/components/bottom-navigation.html)<br />
	* **actions** : \[ MBottomNavAction \]<br />
	* **style** : \[ [MBottomNavStyle](MBottomNavStyle) \]<br />
	* **selected** : DynamicBehaviour\<int\><br />
	* **expander** : DynamicBehaviour\<bool\><br />

* **[MDragDrop](MDragDrop)**<br />
	3px by default<br />
	Draggable and DropSpot in one<br />
	* **id** : [Transform](Transform)\<int\><br />
	* **content** : [Material](Material)<br />
	* **style** : \[ [MDragDropStyle](MDragDropStyle) \]<br />

* **[MTransformTAcc](MTransformTAcc)**<br />
	* **fn** : (**tropic2acc** : (**mat** : [Material](Material), **parentInfo** : TParentInfo, **sheet** : Stylesheet, **metricsOnly** : bool) -> TAcc, **parentInfo** : TParentInfo, **sheet** : Stylesheet, **metricsOnly** : bool) -> TAcc<br />

* **[MStepper](MStepper)**<br />
	A wizard-like stepper<br />
	[Material Guidelines | Steppers](https://material.io/archive/guidelines/components/steppers.html)<br />
	* **steps** : \[ MStep \]<br />
	* **selectedId** : DynamicBehaviour\<int\><br />
	* **type** : [MStepperType](MStepperType)<br />
	* **style** : \[ [MStepperStyle](MStepperStyle) \]<br />

* **[MCarousel](MCarousel)**<br />
	Carousel<br />
	* **contents** : \[ MCarouselContent \]<br />
	* **activeIdx** : DynamicBehaviour\<int\><br />
	* **style** : \[ [MCarouselStyle](MCarouselStyle) \]<br />

* **[MFrame](MFrame)**<br />
	* **margin** : double<br />
	* **radius** : double<br />
	* **style** : \[ [TGraphicsStyle](TGraphicsStyle) \]<br />
	* **box** : [Material](Material)<br />

* **[MRawButton](MRawButton)**<br />
	Use MComponent instead of MRawButton<br />
	MRawButton is left here for backward compatibility<br />
	* **normal** : [Material](Material)<br />
	* **hover** : [Material](Material)<br />
	* **pressed** : [Material](Material)<br />
	* **disabled** : [Material](Material)<br />
	* **shortcut** : string<br />
	* **style** : \[ TButtonStyle \]<br />
	* **state** : \[ [MRawButtonState](MRawButtonState) \]<br />

* **[MDynamicParagraph](MDynamicParagraph)**<br />
	Overrides MColor<br />
	MDynamicParagraph with CenterAlign()/RightAlign() has unlimited width and behaves like filler.<br />
	Use FullWidth() to fill all available width by default<br />
	* **text** : [Transform](Transform)\<string\><br />
	* **style** : \[ [MParagraphStyle](MParagraphStyle) \]<br />

* **[MTextInput](MTextInput)**<br />
	Be sure to make the width a multiple of 8<br />
	If width < 0, takes all available width<br />
	[Material Guidelines | Text Fields](https://material.io/design/components/text-fields.html)<br />
	* **content** : DynamicBehaviour\<string\><br />
	* **style** : \[ [MTextInputStyle](MTextInputStyle) \]<br />
	* **state** : \[ [MTextInputState](MTextInputState) \]<br />

* **[MSmallEditDialog](MSmallEditDialog)**<br />
	Link is deprecated. TODO: add appropriate doc link here.<br />
	[Material Guidelines | Data Table Interactions](https://material.io/archive/guidelines/components/data-tables.html#data-tables-interaction)<br />
	Text input with edit popup. Intended for usage inside MDataTable.<br />
	* **content** : DynamicBehaviour\<string\><br />
	* **style** : \[ [MTextInputStyle](MTextInputStyle) \]<br />
	* **state** : \[ [MTextInputState](MTextInputState) \]<br />

* **[MDynamicDataTable](MDynamicDataTable)**<br />
	A table of information<br />
	[Material Guidelines | Data Tables](https://material.io/design/components/data-tables.html)<br />
	* **columns** : \[ MColumnDynamic \]<br />
	* **rows** : [Transform](Transform)\<\[\[ [Material](Material) \]\]\><br />
	* **style** : \[ [MDataTableStyle](MDataTableStyle) \]<br />

* **[MAutoComplete](MAutoComplete)**<br />
	* **content** : DynamicBehaviour\<string\><br />
	* **dictionaries** : \[ string \]<br />
	* **style** : \[ [MAutoCompleteStyle](MAutoCompleteStyle) \]<br />
	* **state** : \[ [MTextInputState](MTextInputState) \]<br />

* **[MTweak](MTweak)**<br />
	* **style** : \[ [TTweakStyle](TTweakStyle) \]<br />
	* **content** : [Material](Material)<br />
	* **size** : [Material](Material)<br />

* **[MMouseDownAround](MMouseDownAround)**<br />
	* **point** : Maybe\<DynamicBehaviour\<Point\>\><br />
	* **down** : DynamicBehaviour\<bool\><br />
	* **hover** : DynamicBehaviour\<bool\><br />
	* **onClick** : () -> void<br />
	* **m** : [Material](Material)<br />

* **[MClickable](MClickable)**<br />
	Click helpers<br />
	Sends down events to lower z-order elements.<br />
	* **m** : [Material](Material)<br />
	* **onClick** : () -> void<br />

* **[MComponent](MComponent)**<br />
	* **state** : \[ [MButtonState](MButtonState) \]<br />
	* **fn** : (**focus** : MFocus) -> [Material](Material)<br />

* **[MReorderGrids](MReorderGrids)**<br />
	* **items** : \[\[ MReorderItem \]\]<br />
	* **order** : DynamicBehaviour\<\[\[ int \]\]\><br />
	* **style** : \[\[ [MReorderGridStyle](MReorderGridStyle) \]\]<br />
	* **fn** : (\[ [Material](Material) \]) -> [Material](Material)<br />

* **[MReorderGrid](MReorderGrid)**<br />
	Drop spot is always above the hovered line. Intended for using into MList to prevent "gluing" of lines<br />
	* **items** : \[ MReorderItem \]<br />
	* **order** : DynamicBehaviour\<\[ int \]\><br />
	* **style** : \[ [MReorderGridStyle](MReorderGridStyle) \]<br />

* **[MDynamicGroup2](MDynamicGroup2)**<br />
	* **stackChanges** : DynamicBehaviour\<\[ [MGroupChange](MGroupChange) \]\><br />
	* **currentStack** : ref \[ [Material](Material) \]<br />
	* **combiner** : [TCombiner](TCombiner)<br />

* **[MInspect](MInspect)**<br />
	Inspects metrics of m. See MAttach* helpers into material_gui also.<br />
	* **inspectors** : \[ [TInspector](TInspector) \]<br />
	* **m** : [Material](Material)<br />

* **[MBackdrop](MBackdrop)**<br />
	[ Material Guidelines | Backdrop ](https://material.io/design/components/backdrop.html)<br />
	* **header** : [Material](Material)<br />
	* **content** : [Material](Material)<br />
	* **style** : \[ [MBackdropStyle](MBackdropStyle) \]<br />

* **[MAnimator](MAnimator)**<br />
	Helpers for implementing custom elements<br />
	Helper to create simple animations. Try MMEasingAnimation for complicated ones.<br />
	* **m** : [Material](Material)<br />
	* **trigger** : [Transform](Transform)\<bool\><br />
	* **style** : \[ [MAnimatorStyle](MAnimatorStyle) \]<br />

* **[Tropic](Tropic)**<br />
	Tropic types<br />
	* **[TPositionScale](TPositionScale)**<br />
		* **positionScale** : DynamicBehaviour\<PositionScale\><br />
		* **t** : [Tropic](Tropic)<br />

	* **[TEmpty](TEmpty)**<br />
		Practically exact copies of Form<br />

	* **[TText](TText)**<br />
		* **text** : string<br />
		* **style** : \[ [TCharacterStyle](TCharacterStyle) \]<br />

	* **[TParagraph](TParagraph)**<br />
		* **text** : [Transform](Transform)\<string\><br />
		* **style** : \[ [TParagraphStyle](TParagraphStyle) \]<br />

	* **[TGraphics](TGraphics)**<br />
		* **path** : \[ StaticGraphicOp \]<br />
		* **style** : \[ [TGraphicsStyle](TGraphicsStyle) \]<br />

	* **[TDynamicGraphics](TDynamicGraphics)**<br />
		* **path** : [Transform](Transform)\<\[ StaticGraphicOp \]\><br />
		* **style** : [Transform](Transform)\<\[ [TGraphicsStyle](TGraphicsStyle) \]\><br />

	* **[TPicture](TPicture)**<br />
		* **url** : string<br />
		* **style** : \[ [TPictureStyle](TPictureStyle) \]<br />

	* **[TRealHTML](TRealHTML)**<br />
		Keep aspect ratio while scaling to TPictureSize<br />
		* **url** : string<br />
		* **wh** : [Transform](Transform)\<WidthHeight\><br />
		* **style** : \[ RealHTMLStyle \]<br />

	* **[TVideo](TVideo)**<br />
		* **filename** : string<br />
		* **wh** : DynamicBehaviour\<WidthHeight\><br />
		* **style** : \[ [FVideoStyle](FVideoStyle) \]<br />

	* **[TBorder](TBorder)**<br />
		Recursive Forms, modelled after Form with small adjustments<br />
		* **left** : double<br />
		* **top** : double<br />
		* **right** : double<br />
		* **bottom** : double<br />
		* **form** : [Tropic](Tropic)<br />

	* **[TTranslate](TTranslate)**<br />
		* **point** : [Transform](Transform)\<Point\><br />
		* **form** : [Tropic](Tropic)<br />

	* **[TScale](TScale)**<br />
		* **factor** : [Transform](Transform)\<Factor\><br />
		* **form** : [Tropic](Tropic)<br />

	* **[TRotate](TRotate)**<br />
		* **degree** : [Transform](Transform)\<double\><br />
		* **form** : [Tropic](Tropic)<br />

	* **[TAlpha](TAlpha)**<br />
		* **alpha** : [Transform](Transform)\<double\><br />
		* **form** : [Tropic](Tropic)<br />

	* **[TVisible](TVisible)**<br />
		The tropic is NOT destroyed/reconstructed when 'visible' becomes false/true for performance, only hidden.<br />
		See TShow in tropic_gui.flow if you want it to be destroyed and reconstructed.<br />
		* **visible** : [Transform](Transform)\<bool\><br />
		* **tropic** : [Tropic](Tropic)<br />

	* **[TMask](TMask)**<br />
		* **main** : [Tropic](Tropic)<br />
		* **mask** : [Tropic](Tropic)<br />

	* **[TFilter](TFilter)**<br />
		* **filters** : \[ Filters \]<br />
		* **form** : [Tropic](Tropic)<br />

	* **[TCursor](TCursor)**<br />
		* **kind** : CursorShape2<br />
		* **form** : [Tropic](Tropic)<br />

	* **[TCrop](TCrop)**<br />
		* **topleft** : [Transform](Transform)\<Point\><br />
		* **widthHeight** : [Transform](Transform)\<WidthHeight\><br />
		* **form** : [Tropic](Tropic)<br />

	* **[TAccess](TAccess)**<br />
		* **properties** : \[ [FAccessProperty](FAccessProperty) \]<br />
		* **form** : [Tropic](Tropic)<br />

	* **[TInteractive](TInteractive)**<br />
		* **interactivity** : \[ [TInteractivity](TInteractivity) \]<br />
		* **form** : [Tropic](Tropic)<br />

	* **[TBaselineOffset](TBaselineOffset)**<br />
		TODO: Introduce more events here<br />
		MouseWheel, FineGrainMouseWheel - join these to one<br />
		PinchGesture - We have some wrappers for these gestures to make them more robust. See ui/gestures.flow<br />
		SwipeGesture,<br />
		Add the offset to the baseline<br />
		* **offset** : [Transform](Transform)\<double\><br />
		* **tropic** : [Tropic](Tropic)<br />

	* **[TFullWindow](TFullWindow)**<br />
		Provides a way to get a Tropic as full window<br />
		You cannot start with fullscreen on<br />
		* **fullwindow** : DynamicBehaviour\<bool\><br />
		* **tropic** : [Tropic](Tropic)<br />

	* **[TFullScreen](TFullScreen)**<br />
		Provides a way to get a Tropic as full screen<br />
		You cannot start with fullscreen on<br />
		* **fullscreen** : DynamicBehaviour\<bool\><br />
		* **tropic** : [Tropic](Tropic)<br />

	* **[TForm](TForm)**<br />
		An escape hatch to include a Form in Tropic, which gets 0 available. The size is defined by Form.<br />
		* **form** : Form<br />

	* **[TFormIn](TFormIn)**<br />
		An escape hatch to include a Form in Tropic. Will get available as defined by the box. Size is defined by the box.<br />
		* **form** : Form<br />
		* **box** : [Tropic](Tropic)<br />

	* **[TFormAvailable](TFormAvailable)**<br />
		An escape hatch to include a Form in Tropic. Will get available as defined by the box. Size is defined by the form.<br />
		* **form** : Form<br />
		* **box** : [Tropic](Tropic)<br />

	* **[TFForm](TFForm)**<br />
		* **fform** : [FForm](FForm)<br />
		* **metrics** : TFormMetrics<br />

	* **[TSFForm](TSFForm)**<br />
		* **fform** : SFForm<br />
		* **metrics** : TFormMetrics<br />

	* **[TMutable](TMutable)**<br />
		* **tropic** : [Transform](Transform)\<[Tropic](Tropic)\><br />

	* **[TIf](TIf)**<br />
		* **condition** : [Transform](Transform)\<bool\><br />
		* **then** : [Tropic](Tropic)<br />
		* **elset** : [Tropic](Tropic)<br />

	* **[TCase](TCase)**<br />
		Picks the best case based on how much space is available.<br />
		The sizes define the ideal size range for the correspond case.<br />
		The length of the sizes has to match the cases.<br />
		The sizes should reflect the minimum and maximum box that is useful the corresponding case.<br />
		Example: If we have a small version of a UI that does not require more than 100x100 pixels,<br />
		and then a bigger one, we can do this to automatically choose the best one based on the<br />
		available space:<br />
		TCase( [ TFixed(100.0, 100.), TGroup2(TFixed(100.0, 100.0), TFillXY())], [ small, big ] )<br />
		* **sizes** : \[ [Tropic](Tropic) \]<br />
		* **cases** : \[ [Tropic](Tropic) \]<br />

	* **[TConstruct](TConstruct)**<br />
		* **constructors** : \[ () -> () -> void \]<br />
		* **tropic** : [Tropic](Tropic)<br />

	* **[TCreate2](TCreate2)**<br />
		* **current** : ref [Tropic](Tropic)<br />
		* **fn** : () -> [Tropic](Tropic)<br />

	* **[TDispose](TDispose)**<br />
		* **disposers** : \[ () -> void \]<br />
		* **tropic** : [Tropic](Tropic)<br />

	* **[TGroup2](TGroup2)**<br />
		Place boxes on top of each other at the top, left corner<br />
		* **box1** : [Tropic](Tropic)<br />
		* **box2** : [Tropic](Tropic)<br />

	* **[TCols2](TCols2)**<br />
		Place boxes next to each other such that they are top aligned<br />
		* **box1** : [Tropic](Tropic)<br />
		* **box2** : [Tropic](Tropic)<br />

	* **[TBaselineCols2](TBaselineCols2)**<br />
		Place boxes next to each other, aligning their baselines<br />
		* **box1** : [Tropic](Tropic)<br />
		* **baseline** : [Tropic](Tropic)<br />

	* **[TLines2](TLines2)**<br />
		Place boxes on top of each others such that they are left aligned<br />
		* **box1** : [Tropic](Tropic)<br />
		* **box2** : [Tropic](Tropic)<br />

	* **[TBaselineLines2](TBaselineLines2)**<br />
		Place boxes on top of each others such that they are left aligned and keeps baseline of the first box<br />
		* **box1** : [Tropic](Tropic)<br />
		* **box2** : [Tropic](Tropic)<br />

	* **[TAvailable](TAvailable)**<br />
		Define how much space fillers have to work with in this box. If the box is physically larger than maxsize, the box will win.<br />
		* **content** : [Tropic](Tropic)<br />
		* **maxsize** : [Tropic](Tropic)<br />

	* **[TTweak](TTweak)**<br />
		Powerful manipulation with resizing, cropping, alignment.<br />
		Pass TEmpty to size if you want to align content to its metrics (useful for content snapping without any other form).<br />
		* **style** : \[ [TTweakStyle](TTweakStyle) \]<br />
		* **content** : [Tropic](Tropic)<br />
		* **size** : [Tropic](Tropic)<br />

	* **[TZoomFill](TZoomFill)**<br />
		Do not use directly - this part is handled by trender.<br />
		* **box** : [Tropic](Tropic)<br />

	* **[TFillX](TFillX)**<br />
		Grow maximally in the width<br />

	* **[TFillY](TFillY)**<br />
		Grow maximally in the height<br />

	* **[TRounded](TRounded)**<br />
		A rounded rectangle that is as big as the size metrics<br />
		* **nw** : double<br />
		* **ne** : double<br />
		* **lw** : double<br />
		* **le** : double<br />
		* **style** : \[ [TGraphicsStyle](TGraphicsStyle) \]<br />
		* **size** : [Tropic](Tropic)<br />

	* **[TAttach](TAttach)**<br />
		Given a ghost, that defines resizing behaviour, construct a tropic with access to the metrics of the ghost.<br />
		The size is given by the maximum of the ghost and the result.<br />
		* **ghost** : [Tropic](Tropic)<br />
		* **fn** : (TFormMetrics) -> [Tropic](Tropic)<br />

	* **[TSize](TSize)**<br />
		Overrides the size<br />
		* **size** : [Tropic](Tropic)<br />
		* **form** : [Tropic](Tropic)<br />

	* **[TSizeOf](TSizeOf)**<br />
		Retrieves size of trpoic<br />
		* **content** : [Tropic](Tropic)<br />

	* **[TCropSize](TCropSize)**<br />
		Like Crop, except it only crops the size, and not any position<br />
		* **size** : [Tropic](Tropic)<br />
		* **form** : [Tropic](Tropic)<br />

	* **[TShift](TShift)**<br />
		Moves a tropic the distance, so that the size of the distance is placed at 0,0 in the form.<br />
		The size comes from the form. Size is taken from form as is.<br />
		* **form** : [Tropic](Tropic)<br />
		* **distance** : [Tropic](Tropic)<br />

	* **[TMinimumGroup2](TMinimumGroup2)**<br />
		The smallest of two tropics<br />
		* **t1** : [Tropic](Tropic)<br />
		* **t2** : [Tropic](Tropic)<br />

	* **[TSubtractGroup2](TSubtractGroup2)**<br />
		Size is t1 - t2<br />
		* **t1** : [Tropic](Tropic)<br />
		* **t2** : [Tropic](Tropic)<br />

	* **[TDebug](TDebug)**<br />
		Debug a tropic - size is the given color, minimum size is blue rectangle, maximum size is green rectangle<br />
		how much space do we get from the parent - red<br />
		* **color** : int<br />
		* **b** : [Tropic](Tropic)<br />

	* **[TLet](TLet)**<br />
		Define a named value in the given scope. This can be used with TDisplay and TGhost.<br />
		Notice TGhost only works if the named thing is displayed.<br />
		* **name** : string<br />
		* **value** : [Tropic](Tropic)<br />
		* **scope** : [Tropic](Tropic)<br />

	* **[TLetAvailable](TLetAvailable)**<br />
		Works the same as TLet, only takes available as its value.<br />
		* **name** : string<br />
		* **scope** : [Tropic](Tropic)<br />

	* **[TNamespace](TNamespace)**<br />
		Use clean namespace. Inner TLet names won't override any outer TLet and vice versa.<br />
		Inner TDisplay, TGhost, TGhostMin won't see any outer TLet and vice versa.<br />
		* **tropic** : [Tropic](Tropic)<br />

	* **[TDisplay](TDisplay)**<br />
		Displays the named value as defined by TLet.<br />
		* **name** : string<br />

	* **[TGhost](TGhost)**<br />
		Constructs an empty box with the same metrics as the named value. Notice this only works if the named value is TDisplayed<br />
		* **name** : string<br />

	* **[TGhostMin](TGhostMin)**<br />
		Constructs an empty box with the same minimum metrics as the named value. Notice this only works if the named value is TDisplayed<br />
		* **name** : string<br />

	* **[TTag](TTag)**<br />
		Tag this Tropic so that we can find the position with trenderManager later<br />
		* **tag** : int<br />
		* **t** : [Tropic](Tropic)<br />

	* **[TTag2](TTag2)**<br />
		* **setfn** : (**fn** : () -> TransformMatrix) -> void<br />
		* **t** : [Tropic](Tropic)<br />

	* **[TInspect](TInspect)**<br />
		Inspects metrics of t. See TAttach* helpers into tropic_gui also.<br />
		* **inspectors** : \[ [TInspector](TInspector) \]<br />
		* **t** : [Tropic](Tropic)<br />

	* **[TOverride](TOverride)**<br />
		Overrides metrics of t.<br />
		* **overriders** : \[ [TOverrider](TOverrider) \]<br />
		* **t** : [Tropic](Tropic)<br />

	* **[TCssBlock](TCssBlock)**<br />
		* **style** : \[ [TCssStyle](TCssStyle) \]<br />
		* **tropic** : [Tropic](Tropic)<br />

	* **[TNative](TNative)**<br />
		* **fn** : (**maxX** : [Transform](Transform)\<double\>, **maxY** : [Transform](Transform)\<double\>) -> TAcc<br />

	* **[TransformTAcc](TransformTAcc)**<br />
		* **fn** : (**tropic2acc** : (**t** : [Tropic](Tropic), **parentInfo** : TParentInfo, **sheet** : Stylesheet, **metricsOnly** : bool) -> TAcc, **parentInfo** : TParentInfo, **sheet** : Stylesheet, **metricsOnly** : bool) -> TAcc<br />

	* **[TDynamicGroup2](TDynamicGroup2)**<br />
		* **stackChanges** : DynamicBehaviour\<\[ [TGroupChange](TGroupChange) \]\><br />
		* **currentStack** : ref \[ [Tropic](Tropic) \]<br />
		* **combiner** : [TCombiner](TCombiner)<br />


* **MParagraph** -> [Material](Material)<br />
	Restricts available width for paragraph.<br />
	* **text** : string<br />
	* **style** : \[ [MParagraphStyle](MParagraphStyle) \]<br />

* **MFocusClickable** -> [Material](Material)<br />
	Use MComponent instead of MFocusClickable directly<br />
	* **state** : \[ [MButtonState](MButtonState) \]<br />
	* **fn** : (**focus** : MFocus) -> [Material](Material)<br />

* **MVideo** -> [Material](Material)<br />
	* **filename** : string<br />
	* **wh** : DynamicBehaviour\<WidthHeight\><br />
	* **style** : \[ [FVideoStyle](FVideoStyle) \]<br />

* **MEmpty** -> [Material](Material)<br />

* **MPad** -> [Material](Material)<br />
	See also MBorder* helpers into material_gui.flow<br />
	* **x** : double<br />
	* **y** : double<br />
	* **content** : [Material](Material)<br />

* **MOffset** -> [Material](Material)<br />
	* **dx** : double<br />
	* **dy** : double<br />
	* **content** : [Material](Material)<br />

* **MScrollBox** -> [Material](Material)<br />
	* **content** : [Material](Material)<br />

* **MActivate** -> [Material](Material)<br />
	* **content** : [Material](Material)<br />
	* **state** : \[ [MComponentGroupState](MComponentGroupState) \]<br />

* **MActivateMutable** -> [Material](Material)<br />
	* **content** : [Transform](Transform)\<[Material](Material)\><br />
	* **state** : \[ [MComponentGroupState](MComponentGroupState) \]<br />

* **MActivateSelect** -> [Material](Material)<br />
	* **value** : [Transform](Transform)\<?\><br />
	* **fn** : (?) -> [Material](Material)<br />
	* **state** : \[ [MComponentGroupState](MComponentGroupState) \]<br />

* **MSelect** -> [Material](Material)<br />
	* **value** : [Transform](Transform)\<?\><br />
	* **fn** : (?) -> [Material](Material)<br />

* **MComponentGroupSelect** -> [Material](Material)<br />
	* **value** : [Transform](Transform)\<?\><br />
	* **fn** : (?) -> [Material](Material)<br />
	* **state** : \[ [MComponentGroupState](MComponentGroupState) \]<br />

* **MGhost** -> [Material](Material)<br />
	* **name** : string<br />

* **MDisplay** -> [Material](Material)<br />
	* **name** : string<br />

* **MWidthOf** -> [Material](Material)<br />
	* **m** : [Material](Material)<br />

* **MHeightOf** -> [Material](Material)<br />
	* **m** : [Material](Material)<br />

* **MLinesA** -> [Material](Material)<br />
	* **arr** : \[ [Material](Material) \]<br />

* **MLines2A** -> [Material](Material)<br />
	* **m1** : [Material](Material)<br />
	* **m2** : [Material](Material)<br />

* **MBaselineLinesA** -> [Material](Material)<br />
	* **arr** : \[ [Material](Material) \]<br />

* **MBaselineLines2A** -> [Material](Material)<br />
	* **m1** : [Material](Material)<br />
	* **m2** : [Material](Material)<br />

* **MColsA** -> [Material](Material)<br />
	* **m** : \[ [Material](Material) \]<br />

* **MCols2A** -> [Material](Material)<br />
	* **m1** : [Material](Material)<br />
	* **m2** : [Material](Material)<br />

* **MBaselineColsA** -> [Material](Material)<br />
	* **m** : \[ [Material](Material) \]<br />

* **MBaselineCols2A** -> [Material](Material)<br />
	* **m1** : [Material](Material)<br />
	* **m2** : [Material](Material)<br />

* **MGridA** -> [Material](Material)<br />
	* **arr** : \[\[ [Material](Material) \]\]<br />

* **MBorderA** -> [Material](Material)<br />
	* **start** : double<br />
	* **top** : double<br />
	* **end** : double<br />
	* **bottom** : double<br />
	* **m** : [Material](Material)<br />

* **MPadA** -> [Material](Material)<br />
	* **x** : double<br />
	* **y** : double<br />
	* **content** : [Material](Material)<br />

* **MOnTop** -> [Material](Material)<br />
	Help to create common patterns, when you need to place smth at the top<br />
	of another material<br />
	* **base** : [Material](Material)<br />
	* **material** : [Material](Material)<br />

* **MRightShift** -> [Material](Material)<br />
	* **m** : [Material](Material)<br />

* **MLazyOnCondition** -> [Material](Material)<br />
	Construct material only once when condition is or becomes true.<br />
	* **condition** : [Transform](Transform)\<bool\><br />
	* **fn** : () -> [Material](Material)<br />

* **MShowLazy** -> [Material](Material)<br />
	Lazy sibling of MShow.<br />
	* **condition** : [Transform](Transform)\<bool\><br />
	* **fn** : () -> [Material](Material)<br />

* **MLazyList** -> [Material](Material)<br />
	Construct lines in list only when they are in visible space of scroll<br />
	* **lines** : \[ () -> [Material](Material) \]<br />
	* **scrollInspect** : TScrollInspectVisible<br />

* **MLazyListExtended** -> [Material](Material)<br />
	MLazyList with forceLoad - backdoor for loading specific item and items above it without scrolling<br />
	* **lines** : \[ Pair\<() -> [Material](Material), [Transform](Transform)\<bool\>\> \]<br />
	* **scrollInspect** : TScrollInspectVisible<br />

* **MPopupMenu** -> [Material](Material)<br />
	Helper for standard popup menu<br />
	topLeft is catched only when isVisible becomes true<br />
	* **topleft** : DynamicBehaviour\<Point\><br />
	* **isVisible** : DynamicBehaviour\<bool\><br />
	* **items** : \[ [MMenuLine](MMenuLine) \]<br />

* **MTopMost** -> [Material](Material)<br />
	Helper for lifting element up, above popups and dialogs<br />
	* **content** : [Material](Material)<br />
	* **style** : \[ [MTopMostStyle](MTopMostStyle) \]<br />

* **MDashedCircle** -> [Material](Material)<br />
	Helper for creating dashed or dotted circle<br />
	* **radius** : double<br />
	* **dashNumber** : int<br />
	* **color** : [MColor](MColor)<br />

* **MEditGrid** -> [Material](Material)<br />
	* **items** : \[\[ MEGItem \]\]<br />
	* **style** : \[ MEGItemStyle \]<br />

* **MEGItem2M** -> [Material](Material)<br />
	* **item** : MEGItem<br />
	* **gstyle** : \[ MEGItemStyle \]<br />

* **makeMRealHTML** -> [Material](Material)<br />
	* **key** : string<br />
	* **html** : [MRealHTML](MRealHTML)<br />

* **MRealHTMLCrossDomain** -> [Material](Material)<br />
	* **url** : string<br />
	* **domain** : string<br />
	* **wh** : [Transform](Transform)\<WidthHeight\><br />
	* **sendChannel** : DynamicBehaviour\<string\><br />
	* **receiveChannel** : DynamicBehaviour\<string\><br />
	* **targetOrigin** : string<br />
	* **key** : string<br />
	* **onLoaded** : () -> void<br />
	* **zoomEnabled** : [Transform](Transform)\<bool\><br />

* **MRealHTMLCrossDomain2** -> [Material](Material)<br />
	* **url** : string<br />
	* **domain** : string<br />
	* **wh** : [Transform](Transform)\<WidthHeight\><br />
	* **sendChannel** : DynamicBehaviour\<string\><br />
	* **receiveChannel** : DynamicBehaviour\<string\><br />
	* **targetOrigin** : string<br />
	* **key** : string<br />
	* **onLoaded** : () -> void<br />
	* **onError** : (string) -> void<br />
	* **zoomEnabled** : [Transform](Transform)\<bool\><br />

* **MReorderCols** -> [Material](Material)<br />
	Changes items on every dragging ends<br />
	* **items** : DynamicBehaviour\<\[ ? \]\><br />
	* **materialize** : (?) -> [Material](Material)<br />
	* **style** : \[ MReorderStyle \]<br />

* **MReorderLines** -> [Material](Material)<br />
	* **items** : DynamicBehaviour\<\[ ? \]\><br />
	* **materialize** : (?) -> [Material](Material)<br />
	* **style** : \[ MReorderStyle \]<br />

* **SelectMLines** -> [Material](Material)<br />
	index - position in array, id - unique identifier<br />
	* **values** : [Transform](Transform)\<\[ ? \]\><br />
	* **makeMaterialFn** : (**index** : [Transform](Transform)\<int\>, **id** : int, ?) -> [Material](Material)<br />

* **SelectMLinesA** -> [Material](Material)<br />
	* **values** : [Transform](Transform)\<\[ ? \]\><br />
	* **makeMaterialFn** : (**index** : [Transform](Transform)\<int\>, **id** : int, ?) -> [Material](Material)<br />

* **SelectMCols** -> [Material](Material)<br />
	* **values** : [Transform](Transform)\<\[ ? \]\><br />
	* **makeMaterialFn** : (**index** : [Transform](Transform)\<int\>, **id** : int, ?) -> [Material](Material)<br />

* **SelectMColsA** -> [Material](Material)<br />
	* **values** : [Transform](Transform)\<\[ ? \]\><br />
	* **makeMaterialFn** : (**index** : [Transform](Transform)\<int\>, **id** : int, ?) -> [Material](Material)<br />

* **SelectMGroup** -> [Material](Material)<br />
	* **values** : [Transform](Transform)\<\[ ? \]\><br />
	* **makeMaterialFn** : (**index** : [Transform](Transform)\<int\>, **id** : int, ?) -> [Material](Material)<br />

* **MAudioPlayer** -> [Material](Material)<br />
	* **filename** : string<br />
	* **style** : \[ [MAudioPlayerStyle](MAudioPlayerStyle) \]<br />

* **MMultiAudioPlayer** -> [Material](Material)<br />
	FVideoTimeRange style disabled<br />
	* **filenames** : \[ string \]<br />
	* **mstyle** : \[ [MMultiAudioPlayerStyle](MMultiAudioPlayerStyle) \]<br />

* **MInlinePopup** -> [Material](Material)<br />
	use to place material on top of placeholder over other elements<br />
	* **manager** : MaterialManager<br />
	* **placeholder** : [Material](Material)<br />
	* **positionScale** : [Transform](Transform)\<PositionScale\><br />
	* **popup** : [Material](Material)<br />

* **MInlinePopupPosition** -> [Material](Material)<br />
	* **manager** : MaterialManager<br />
	* **placeholder** : [Material](Material)<br />
	* **position** : [Transform](Transform)\<Point\><br />
	* **popup** : [Material](Material)<br />

* **MDropDownOrAutoComplete** -> [Material](Material)<br />
	* **items** : \[ string \]<br />
	* **selected** : DynamicBehaviour\<int\><br />
	* **style** : \[ [MDropDownOrAutoCompleteStyle](MDropDownOrAutoCompleteStyle) \]<br />

* **MCollapsingBox** -> [Material](Material)<br />
	Intended for MAutoComplete case.<br />
	* **content** : [Material](Material)<br />
	* **yTrans** : [Transform](Transform)\<double\><br />
	* **expand** : [Transform](Transform)\<bool\><br />
	* **absoluteOffsetMode** : bool<br />
	* **fade** : bool<br />

* **MHTMLStage** -> [Material](Material)<br />
	Construct an HTML stage with the given metrics<br />
	* **wh** : [Transform](Transform)\<WidthHeight\><br />
	* **constructor** : (**stage** : native) -> () -> void<br />

* **MLinesSeparated** -> [Material](Material)<br />
	* **values** : \[ [Material](Material) \]<br />

* **MColsSeparated** -> [Material](Material)<br />
	* **values** : \[ [Material](Material) \]<br />

* **MPictureFill** -> [Material](Material)<br />
	* **picURL** : string<br />
	* **style** : \[ [MPictureStyle](MPictureStyle) \]<br />

* **MPictureFit** -> [Material](Material)<br />
	* **picURL** : string<br />
	* **style** : \[ [MPictureStyle](MPictureStyle) \]<br />

* **MTabs** -> [Material](Material)<br />
	* **tabs** : \[ MTab \]<br />
	* **selected** : DynamicBehaviour\<int\><br />
	* **style** : \[ [MTabsStyle](MTabsStyle) \]<br />

* **MDataTable** -> [Material](Material)<br />
	* **columns** : \[ MColumnDynamic \]<br />
	* **rows** : \[\[ [Material](Material) \]\]<br />
	* **style** : \[ [MDataTableStyle](MDataTableStyle) \]<br />

* **MAttachBox** -> [Material](Material)<br />
	Bunch of helpers to inspect sizes. Consider using MInspect also.<br />
	* **m** : [Material](Material)<br />
	* **box** : DynamicBehaviour\<WidthHeight\><br />

* **MAttachWidth** -> [Material](Material)<br />
	* **m** : [Material](Material)<br />
	* **width** : DynamicBehaviour\<double\><br />

* **MAttachHeight** -> [Material](Material)<br />
	* **m** : [Material](Material)<br />
	* **height** : DynamicBehaviour\<double\><br />

* **MAttachWidthHeight** -> [Material](Material)<br />
	* **m** : [Material](Material)<br />
	* **width** : DynamicBehaviour\<double\><br />
	* **height** : DynamicBehaviour\<double\><br />

* **MAttachAvailable** -> [Material](Material)<br />
	* **m** : [Material](Material)<br />
	* **box** : DynamicBehaviour\<WidthHeight\><br />

* **MAttachAvailableWidth** -> [Material](Material)<br />
	* **m** : [Material](Material)<br />
	* **width** : DynamicBehaviour\<double\><br />

* **MAttachAvailableHeight** -> [Material](Material)<br />
	* **m** : [Material](Material)<br />
	* **height** : DynamicBehaviour\<double\><br />

* **MAttachAvailableWidthHeight** -> [Material](Material)<br />
	* **m** : [Material](Material)<br />
	* **width** : DynamicBehaviour\<double\><br />
	* **height** : DynamicBehaviour\<double\><br />

* **MAttachBox2** -> [Material](Material)<br />
	Inspects m, draws content<br />
	* **m** : [Material](Material)<br />
	* **box** : DynamicBehaviour\<WidthHeight\><br />
	* **content** : [Material](Material)<br />

* **MAttachWidth2** -> [Material](Material)<br />
	* **m** : [Material](Material)<br />
	* **width** : DynamicBehaviour\<double\><br />
	* **content** : [Material](Material)<br />

* **MAttachHeight2** -> [Material](Material)<br />
	* **m** : [Material](Material)<br />
	* **height** : DynamicBehaviour\<double\><br />
	* **content** : [Material](Material)<br />

* **MAttachBoxThrottle** -> [Material](Material)<br />
	Special cases to inspect<br />
	* **m** : [Material](Material)<br />
	* **box** : DynamicBehaviour\<WidthHeight\><br />
	* **maxDelta** : int<br />

* **MThrottleMetrics** -> [Material](Material)<br />
	* **m** : [Material](Material)<br />
	* **maxDelta** : int<br />

* **MAvailableWidth** -> [Material](Material)<br />
	Helpers to set available for only width, only height, or both<br />
	* **m** : [Material](Material)<br />
	* **available** : [Transform](Transform)\<double\><br />

* **MAvailableHeight** -> [Material](Material)<br />
	* **m** : [Material](Material)<br />
	* **available** : [Transform](Transform)\<double\><br />

* **MAvailableWidthHeight** -> [Material](Material)<br />
	* **m** : [Material](Material)<br />
	* **width** : [Transform](Transform)\<double\><br />
	* **height** : [Transform](Transform)\<double\><br />

* **MAlignStart** -> [Material](Material)<br />
	MAlign helpers<br />
	* **m** : [Material](Material)<br />

* **MAlignEnd** -> [Material](Material)<br />
	Align left if LTR, align right if RTL<br />
	* **m** : [Material](Material)<br />

* **MAlignStartFill** -> [Material](Material)<br />
	Align right if LTR, align left if RTL<br />
	* **m** : [Material](Material)<br />

* **MAlignEndFill** -> [Material](Material)<br />
	* **m** : [Material](Material)<br />

* **MAlignLeft** -> [Material](Material)<br />
	* **m** : [Material](Material)<br />

* **MAlignTop** -> [Material](Material)<br />
	* **m** : [Material](Material)<br />

* **MAlignRight** -> [Material](Material)<br />
	* **m** : [Material](Material)<br />

* **MAlignBottom** -> [Material](Material)<br />
	* **m** : [Material](Material)<br />

* **MAlignTopLeft** -> [Material](Material)<br />
	* **m** : [Material](Material)<br />

* **MAlignTopCenter** -> [Material](Material)<br />
	* **m** : [Material](Material)<br />

* **MAlignTopRight** -> [Material](Material)<br />
	* **m** : [Material](Material)<br />

* **MAlignCenterRight** -> [Material](Material)<br />
	* **m** : [Material](Material)<br />

* **MAlignBottomRight** -> [Material](Material)<br />
	* **m** : [Material](Material)<br />

* **MAlignBottomCenter** -> [Material](Material)<br />
	* **m** : [Material](Material)<br />

* **MAlignBottomLeft** -> [Material](Material)<br />
	* **m** : [Material](Material)<br />

* **MAlignCenterLeft** -> [Material](Material)<br />
	* **m** : [Material](Material)<br />

* **MBorder4** -> [Material](Material)<br />
	MBorder helpers<br />
	MBorder with equal borders on all 4 sides<br />
	* **border** : double<br />
	* **m** : [Material](Material)<br />

* **MBorderT** -> [Material](Material)<br />
	Dynamic version of MBorder<br />
	* **left** : [Transform](Transform)\<double\><br />
	* **top** : [Transform](Transform)\<double\><br />
	* **right** : [Transform](Transform)\<double\><br />
	* **bottom** : [Transform](Transform)\<double\><br />
	* **m** : [Material](Material)<br />

* **MDebugMetrics** -> [Material](Material)<br />
	MDebug helpers<br />
	MDebug that shows metrics on top of the material<br />
	* **c** : int<br />
	* **m** : [Material](Material)<br />

* **MDebugPositionScale** -> [Material](Material)<br />
	* **c** : int<br />
	* **m** : [Material](Material)<br />

* **MDebugConstruct** -> [Material](Material)<br />
	* **tag** : string<br />
	* **m** : [Material](Material)<br />

* **MDebugRed** -> [Material](Material)<br />
	* **m** : [Material](Material)<br />

* **MDebugGreen** -> [Material](Material)<br />
	* **m** : [Material](Material)<br />

* **MDebugBlue** -> [Material](Material)<br />
	* **m** : [Material](Material)<br />

* **MDebugPurple** -> [Material](Material)<br />
	* **m** : [Material](Material)<br />

* **MDebugMetricsRed** -> [Material](Material)<br />
	* **m** : [Material](Material)<br />

* **MDebugMetricsGreen** -> [Material](Material)<br />
	* **m** : [Material](Material)<br />

* **MDebugMetricsBlue** -> [Material](Material)<br />
	* **m** : [Material](Material)<br />

* **MDebugMetricsPurple** -> [Material](Material)<br />
	* **m** : [Material](Material)<br />

* **MDebugInteractive** -> [Material](Material)<br />
	* **m** : [Material](Material)<br />

* **MGroupWithoutMetrics** -> [Material](Material)<br />
	MGroup with zero metrics<br />
	Useful inside complicated components with lots of layers, metrics of which aren't used<br />
	* **g** : \[ [Material](Material) \]<br />

* **MGroup2WithoutMetrics** -> [Material](Material)<br />
	* **g1** : [Material](Material)<br />
	* **g2** : [Material](Material)<br />

* **MGroupSameMetrics** -> [Material](Material)<br />
	* **g** : \[ [Material](Material) \]<br />

* **MGroup2SameMetrics** -> [Material](Material)<br />
	* **g1** : [Material](Material)<br />
	* **g2** : [Material](Material)<br />

* **MFixed** -> [Material](Material)<br />
	* **x** : double<br />
	* **y** : double<br />

* **MFixedX** -> [Material](Material)<br />
	* **x** : double<br />

* **MFixedY** -> [Material](Material)<br />
	* **y** : double<br />

* **MFillXY** -> [Material](Material)<br />

* **MFillX** -> [Material](Material)<br />

* **MFillY** -> [Material](Material)<br />

* **MFillXH** -> [Material](Material)<br />
	* **h** : double<br />

* **MFillWY** -> [Material](Material)<br />
	* **w** : double<br />

* **MSelect2** -> [Material](Material)<br />
	* **v1** : [Transform](Transform)\<?\><br />
	* **v2** : [Transform](Transform)\<??\><br />
	* **fn** : (?, ??) -> [Material](Material)<br />

* **MSelect3** -> [Material](Material)<br />
	* **v1** : [Transform](Transform)\<?\><br />
	* **v2** : [Transform](Transform)\<??\><br />
	* **v3** : [Transform](Transform)\<???\><br />
	* **fn** : (?, ??, ???) -> [Material](Material)<br />

* **MSelect4** -> [Material](Material)<br />
	* **v1** : [Transform](Transform)\<?\><br />
	* **v2** : [Transform](Transform)\<??\><br />
	* **v3** : [Transform](Transform)\<???\><br />
	* **v4** : [Transform](Transform)\<????\><br />
	* **fn** : (?, ??, ???, ????) -> [Material](Material)<br />

* **MSelect5** -> [Material](Material)<br />
	* **v1** : [Transform](Transform)\<?\><br />
	* **v2** : [Transform](Transform)\<??\><br />
	* **v3** : [Transform](Transform)\<???\><br />
	* **v4** : [Transform](Transform)\<????\><br />
	* **v5** : [Transform](Transform)\<?????\><br />
	* **fn** : (?, ??, ???, ????, ?????) -> [Material](Material)<br />

* **MSelectConstantMetrics** -> [Material](Material)<br />
	* **value** : [Transform](Transform)\<?\><br />
	* **fn** : (?) -> [Material](Material)<br />

* **MCopySize** -> [Material](Material)<br />
	Copies size of content to copyFn, copyFn result has no effect on overall metrics<br />
	If above is true result of copyFn is placed on top of content<br />
	Useful when you need to place TInteractive above or below another one<br />
	* **content** : [Material](Material)<br />
	* **copyFn** : ([Tropic](Tropic)) -> [Material](Material)<br />
	* **above** : bool<br />

* **MCopySize2** -> [Material](Material)<br />
	Similar to MCopySize, only resulting material has metrics of copyFn<br />
	copyFn has two parameters: size of the content, and content itself<br />
	* **content** : [Material](Material)<br />
	* **copyFn** : ([Tropic](Tropic), [Material](Material)) -> [Material](Material)<br />

* **MProportionGrid** -> [Material](Material)<br />
	* **c** : \[\[ Pair\<[Transform](Transform)\<Factor\>, [Material](Material)\> \]\]<br />

* **MProportionLines** -> [Material](Material)<br />
	* **c** : \[ Pair\<[Transform](Transform)\<double\>, [Material](Material)\> \]<br />

* **MProportionCols** -> [Material](Material)<br />
	* **c** : \[ Pair\<[Transform](Transform)\<double\>, [Material](Material)\> \]<br />

* **MProportionBaselineCols** -> [Material](Material)<br />
	* **c** : \[ Pair\<[Transform](Transform)\<double\>, [Material](Material)\> \]<br />

* **MProportionColsA** -> [Material](Material)<br />
	* **c** : \[ Pair\<[Transform](Transform)\<double\>, [Material](Material)\> \]<br />

* **MSizedWidth** -> [Material](Material)<br />
	* **width** : [Transform](Transform)\<double\><br />
	* **height** : double<br />

* **MSizedHeight** -> [Material](Material)<br />
	* **width** : double<br />
	* **height** : [Transform](Transform)\<double\><br />

* **MColsXCenter** -> [Material](Material)<br />
	Common helpers of centering a number of tropics<br />
	* **cols** : \[ [Material](Material) \]<br />

* **MColsYCenter** -> [Material](Material)<br />
	* **cols** : \[ [Material](Material) \]<br />

* **MBaselineColsXCenter** -> [Material](Material)<br />
	* **cols** : \[ [Material](Material) \]<br />

* **MBaselineColsYCenter** -> [Material](Material)<br />
	* **cols** : \[ [Material](Material) \]<br />

* **MColsYCenterA** -> [Material](Material)<br />
	* **cols** : \[ [Material](Material) \]<br />

* **MLinesXCenter** -> [Material](Material)<br />
	* **lines** : \[ [Material](Material) \]<br />

* **MLinesYCenter** -> [Material](Material)<br />
	* **lines** : \[ [Material](Material) \]<br />

* **MBaselineLinesXCenter** -> [Material](Material)<br />
	* **lines** : \[ [Material](Material) \]<br />

* **MBaselineLinesYCenter** -> [Material](Material)<br />
	* **lines** : \[ [Material](Material) \]<br />

* **MColsCenterY** -> [Material](Material)<br />
	Deprecated. Use MColsYCenter instead.<br />
	* **items** : \[ [Material](Material) \]<br />

* **MColsSameWidth** -> [Material](Material)<br />
	* **cols** : \[ [Material](Material) \]<br />

* **MColsSameHeight** -> [Material](Material)<br />
	* **cols** : \[ [Material](Material) \]<br />

* **MLinesSameWidth** -> [Material](Material)<br />
	* **lines** : \[ [Material](Material) \]<br />

* **MLinesSameHeight** -> [Material](Material)<br />
	* **lines** : \[ [Material](Material) \]<br />

* **MLines2InvertZorder** -> [Material](Material)<br />
	Same as MLines2, only m1 is above m2 in zorder<br />
	Useful if you have for example a toolbar with shadow that has to overlap content below<br />
	* **m1** : [Material](Material)<br />
	* **m2** : [Material](Material)<br />

* **MZoomToFit** -> [Material](Material)<br />
	if the content fits in the box then it returns the content<br />
	if the content does not fit then it returns a zoomed out content<br />
	the final metrics is a metrics of the final content<br />
	* **content** : [Material](Material)<br />
	* **box** : [Material](Material)<br />

* **MRotate90** -> [Material](Material)<br />
	Helpers for turning Material<br />
	* **m** : [Material](Material)<br />

* **MRotate90Left** -> [Material](Material)<br />
	* **m** : [Material](Material)<br />

* **MCropWidth** -> [Material](Material)<br />
	* **content** : [Material](Material)<br />
	* **width** : [Material](Material)<br />

* **MCropHeight** -> [Material](Material)<br />
	* **content** : [Material](Material)<br />
	* **height** : [Material](Material)<br />

* **MEvenGrid** -> [Material](Material)<br />
	* **content** : \[\[ [Material](Material) \]\]<br />

* **MFixSizeKeepBaseline** -> [Material](Material)<br />
	* **m** : [Material](Material)<br />
	* **size** : [Material](Material)<br />

* **MBaseline** -> [Material](Material)<br />
	* **baseline** : [Transform](Transform)\<double\><br />
	* **m** : [Material](Material)<br />

* **MFrameT** -> [Material](Material)<br />
	Dynamic version of MFrame<br />
	* **margin** : [Transform](Transform)\<double\><br />
	* **radius** : [Transform](Transform)\<double\><br />
	* **style** : \[ [TGraphicsStyle](TGraphicsStyle) \]<br />
	* **box** : [Material](Material)<br />

* **MFrameCustom** -> [Material](Material)<br />
	* **l** : double<br />
	* **tl** : double<br />
	* **tlRounded** : bool<br />
	* **t** : double<br />
	* **tr** : double<br />
	* **trRounded** : bool<br />
	* **r** : double<br />
	* **br** : double<br />
	* **brRounded** : bool<br />
	* **b** : double<br />
	* **bl** : double<br />
	* **blRounded** : bool<br />
	* **style** : \[ [TGraphicsStyle](TGraphicsStyle) \]<br />
	* **box** : [Material](Material)<br />

* **MDynamicText** -> [Material](Material)<br />
	Helper for dynamic text<br />
	* **text** : [Transform](Transform)\<string\><br />
	* **style** : \[ [MParagraphStyle](MParagraphStyle) \]<br />

* **MHTMLText** -> [Material](Material)<br />
	Allows to write html-string like "this is <i>italic</i> and <b>bold</b> text".<br />
	It works only in JS<br />
	* **text** : string<br />
	* **style** : \[ [MTextStyle](MTextStyle) \]<br />

* **MHTMLDynamicText** -> [Material](Material)<br />
	* **text** : [Transform](Transform)\<string\><br />
	* **style** : \[ [MParagraphStyle](MParagraphStyle) \]<br />

* **MLoading** -> [Material](Material)<br />
	Show text and progressbar below<br />
	* **text** : string<br />

* **MTransformTAcc2** -> [Material](Material)<br />
	Simplified version of MTransformTAcc<br />
	* **fn** : (([Material](Material)) -> TAcc) -> TAcc<br />

* **MConstructRenderable** -> [Material](Material)<br />
	* **constructors** : \[ () -> () -> void \]<br />
	* **m** : [Material](Material)<br />

* **MZoomMax** -> [Material](Material)<br />
	Zoom material if its metrics are bigger than maxWH<br />
	* **m** : [Material](Material)<br />
	* **maxWH** : [Transform](Transform)\<WidthHeight\><br />

* **MZoomMaxWidth** -> [Material](Material)<br />
	Zoom material if its width is bigger than maxWidth<br />
	* **m** : [Material](Material)<br />
	* **maxWidth** : [Transform](Transform)\<double\><br />

* **MZoomMaxHeight** -> [Material](Material)<br />
	Zoom material if its height is bigger than maxHeight<br />
	* **m** : [Material](Material)<br />
	* **maxHeight** : [Transform](Transform)\<double\><br />

* **disableMMouseWheelBelow** -> [Material](Material)<br />
	Helpers to make Material not transparent for events<br />
	* **content** : [Material](Material)<br />

* **disableMInteractivesBelow** -> [Material](Material)<br />
	* **content** : [Material](Material)<br />

* **blockMInteractives** -> [Material](Material)<br />
	Helper to create event blocker layer above element<br />
	* **content** : [Material](Material)<br />

* **MMouseWheelInteractive** -> [Material](Material)<br />
	* **m** : [Material](Material)<br />
	* **deltaX** : (double) -> bool<br />
	* **deltaY** : (double) -> bool<br />

* **M3DStage** -> [Material](Material)<br />
	* **scene** : [F3DObject](F3DObject)<br />
	* **camera** : [F3DObject](F3DObject)<br />
	* **size** : [Material](Material)<br />
	* **style** : \[ [F3DStageStyle](F3DStageStyle) \]<br />

* **MCanvas** -> [Material](Material)<br />
	Draws content with 'canvas' renderer<br />
	Works only in js with 'html' renderer, for other targets identical to regular clip<br />
	WARNING: Doesn't support native widgets making it applicable only to groups of graphical objects<br />
	* **content** : [Material](Material)<br />

* **MDecorator** -> [Material](Material)<br />
	* **m** : [Material](Material)<br />
	* **decorators** : \[ Pair\<[Transform](Transform)\<bool\>, ([Transform](Transform)\<WidthHeight\>) -> [Material](Material)\> \]<br />
	* **above** : bool<br />

* **MSafeArea** -> [Material](Material)<br />
	Area with borders equal to device notch or other screen inbounds<br />
	* **m** : [Material](Material)<br />

* **MSafeAreaLeft** -> [Material](Material)<br />
	* **m** : [Material](Material)<br />

* **MSafeAreaTop** -> [Material](Material)<br />
	* **m** : [Material](Material)<br />

* **MSafeAreaRight** -> [Material](Material)<br />
	* **m** : [Material](Material)<br />

* **MSafeAreaBottom** -> [Material](Material)<br />
	* **m** : [Material](Material)<br />

* **MMoveClip** -> [Material](Material)<br />
	* **m** : [Material](Material)<br />
	* **fn** : ([Tropic](Tropic)) -> void<br />

* **MIfFits** -> [Material](Material)<br />
	Shows fullSizeContent only if available space is greater than minimum size required to show it<br />
	Otherwise shows reducedSizeContent<br />
	* **fullSizeContent** : [Material](Material)<br />
	* **reducedSizeContent** : [Material](Material)<br />

* **MIfFitsWidth** -> [Material](Material)<br />
	* **fullSizeContent** : [Material](Material)<br />
	* **reducedSizeContent** : [Material](Material)<br />

* **MIfFitsHeight** -> [Material](Material)<br />
	* **fullSizeContent** : [Material](Material)<br />
	* **reducedSizeContent** : [Material](Material)<br />

* **MShowIfFits** -> [Material](Material)<br />
	Shows content only if available space is greater than minimum size required to show it<br />
	* **content** : [Material](Material)<br />

* **MShowIfFitsWidth** -> [Material](Material)<br />
	* **content** : [Material](Material)<br />

* **MShowIfFitsHeight** -> [Material](Material)<br />
	* **content** : [Material](Material)<br />

* **M3DEditorProperties2MTabs** -> [Material](Material)<br />
	* **editor** : [M3DEditor](M3DEditor)<br />

