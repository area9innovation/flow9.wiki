## Flow Wiki<br />

### **Material**<br />


* **[MText](MText)**<br />
	<br />
	Text<br />
	<br />

	* **text** - string <br />
	* **style** - \[[MTextStyle](MTextStyle)\] <br />


* **[MIcon](MIcon)**<br />
	Exhaustive list here:<br />
	[Icon Font](https://github.com/google/material-design-icons/blob/master/iconfont/codepoints)<br />

	* **name** - string <br />
		Name of the icon from [Material Icons](https://www.google.com/design/icons/) <br />
	* **style** - \[[MIconStyle](MIconStyle)\] <br />


* **[MLetterIcon](MLetterIcon)**<br />
	Best with single-letter text<br />

	* **text** - string <br />
	* **iconStyle** - \[[MIconStyle](MIconStyle)\] <br />
	* **textStyle** - \[[MTextStyle](MTextStyle)\] <br />


* **[MTextButton](MTextButton)**<br />
	<br />
	Buttons (see also under Icons)<br />
	<br />
	[Material Guidelines | Buttons](https://www.google.com/design/spec/components/buttons.html)<br />

	* **text** - string <br />
	* **onClick** - () -> void <br />
	* **style** - \[[MTextButtonStyle](MTextButtonStyle)\] <br />
	* **state** - \[[MButtonState](MButtonState)\] <br />


* **[MTextClickable](MTextClickable)**<br />

	* **text** - string <br />
	* **onClick** - () -> void <br />
	* **style** - \[[MClickableTextStyle](MClickableTextStyle)\] <br />
	* **state** - \[[MButtonState](MButtonState)\] <br />


* **[MIconButton](MIconButton)**<br />
	MIconButton by default has borders that are half of its size, to override this use MIconButtonBorder.<br />

	* **name** - string <br />
		Name of the icon from [Material Icons](https://www.google.com/design/icons/) <br />
	* **onClick** - () -> void <br />
	* **style** - \[[MIconButtonStyle](MIconButtonStyle)\] <br />
	* **state** - \[[MButtonState](MButtonState)\] <br />


* **[MFloatingButton](MFloatingButton)**<br />
	[Material Guidelines | Floating Action Button](https://www.google.com/design/spec/components/buttons-floating-action-button.html)<br />

	* **icon** - string <br />
	* **style** - \[[MFabStyle](MFabStyle)\] <br />
	* **state** - \[[MButtonState](MButtonState)\] <br />


* **[MBackground](MBackground)**<br />
	<br />
	Low-level, Tropic-like<br />
	<br />
	Draws a white or dark background for the content with a margin, with a shadow according to the depth<br />

	* **depth** - int <br />
	* **m** - [Material](Material) <br />


* **[MList](MList)**<br />
	<br />
	Lists, dropdown, tables<br />
	<br />
	[Material Guidelines | Lists](https://www.google.com/design/spec/components/lists.html)<br />

	* **lines** - \[[MListLine](MListLine)\] <br />
	* **style** - \[[MListStyle](MListStyle)\] <br />
	* **state** - \[[MListState](MListState)\] <br />


* **[MDropDown](MDropDown)**<br />
	The non-specified string is used when the current item is outside the range of items<br />
	[Material Guidelines | Dropdown Buttons](https://www.google.com/design/spec/components/buttons.html#buttons-dropdown-buttons)<br />

	* **current** - DynamicBehaviour\<int\> <br />
	* **nonSpecified** - string <br />
	* **items** - \[string\] <br />
	* **style** - \[[MDropDownStyle](MDropDownStyle)\] <br />


* **[MMultiSelectDropDown](MMultiSelectDropDown)**<br />

	* **selected** - DynamicBehaviour\<\[int\]\> <br />
	* **items** - \[string\] <br />
	* **style** - \[[MMultiSelectDropDownStyle](MMultiSelectDropDownStyle)\] <br />


* **[MDatePicker](MDatePicker)**<br />
	<br />
	Time and date picker<br />
	<br />
	[Material Guidelines | Date Picker](https://www.google.com/design/spec/components/pickers.html#pickers-date-pickers)<br />

	* **date** - DynamicBehaviour\<Date\> <br />
	* **style** - \[[MDatePickerStyle](MDatePickerStyle)\] <br />


* **[MTimePicker](MTimePicker)**<br />
	[Material Guidelines | Time Picker](https://www.google.com/design/spec/components/pickers.html#pickers-time-pickers)<br />
	Only handles the time part of the time, on update sets seconds to 0<br />

	* **time** - DynamicBehaviour\<Time\> <br />
	* **style** - \[[MTimePickerStyle](MTimePickerStyle)\] <br />


* **[MColorPicker](MColorPicker)**<br />

	* **color** - DynamicBehaviour\<[MColor](MColor)\> <br />
	* **style** - \[[MColorPickerStyle](MColorPickerStyle)\] <br />


* **[MColorPickerMultiSelect](MColorPickerMultiSelect)**<br />

	* **colors** - DynamicBehaviour\<Set\<[MColor](MColor)\>\> <br />
	* **style** - \[[MColorPickerMultiSelectStyle](MColorPickerMultiSelectStyle)\] <br />


* **[MAvatar](MAvatar)**<br />
	Picture centered and resized to fit circle (18 dp radius by default)<br />

	* **imageurl** - string <br />
	* **style** - \[[MAvatarStyle](MAvatarStyle)\] <br />


* **[MProgressBar](MProgressBar)**<br />
	[Material Guidelines | Progress Acivity](https://www.google.com/design/spec/components/progress-activity.html)<br />
	indeterminate<br />

	* **style** - \[[MProgressBarStyle](MProgressBarStyle)\] <br />


* **[MProgressCircle](MProgressCircle)**<br />

	* **style** - \[[MProgressCircleStyle](MProgressCircleStyle)\] <br />


* **[MProgressBarDeterm](MProgressBarDeterm)**<br />
	determinate, percent should grow from 0.0 to 1.0<br />
	If size.width < 0, fill x. If size.height < 0, use default height.<br />

	* **percent** - [Transform](Transform)\<double\> <br />
	* **style** - \[[MProgressBarStyle](MProgressBarStyle)\] <br />


* **[MProgressCircleDeterm](MProgressCircleDeterm)**<br />

	* **percent** - [Transform](Transform)\<double\> <br />
	* **style** - \[[MProgressCircleStyle](MProgressCircleStyle)\] <br />


* **[MRipple](MRipple)**<br />
	TODO: Describe what this is<br />

	* **m** - [Material](Material) <br />


* **[MRippleCircle](MRippleCircle)**<br />

	* **m** - [Material](Material) <br />


* **[MSeparator](MSeparator)**<br />
	1dp separator<br />

	* **horizontal** - bool <br />


* **[MSeparatorSize](MSeparatorSize)**<br />

	* **horizontal** - bool <br />
	* **minSize** - double <br />


* **[MBaselineCols](MBaselineCols)**<br />

	* **m** - \[[Material](Material)\] <br />


* **[MBaselineLines](MBaselineLines)**<br />

	* **m** - \[[Material](Material)\] <br />


* **[MGrid](MGrid)**<br />

	* **m** - \[\[[Material](Material)\]\] <br />


* **[MLines](MLines)**<br />

	* **m** - \[[Material](Material)\] <br />


* **[MCols](MCols)**<br />

	* **m** - \[[Material](Material)\] <br />


* **[MGroup](MGroup)**<br />

	* **m** - \[[Material](Material)\] <br />


* **[MLines2](MLines2)**<br />

	* **m1** - [Material](Material) <br />
	* **m2** - [Material](Material) <br />


* **[MCols2](MCols2)**<br />

	* **m1** - [Material](Material) <br />
	* **m2** - [Material](Material) <br />


* **[MGroup2](MGroup2)**<br />

	* **m1** - [Material](Material) <br />
	* **m2** - [Material](Material) <br />


* **[MBaselineCols2](MBaselineCols2)**<br />

	* **m1** - [Material](Material) <br />
	* **m2** - [Material](Material) <br />


* **[MBaselineLines2](MBaselineLines2)**<br />

	* **m1** - [Material](Material) <br />
	* **m2** - [Material](Material) <br />


* **[MMinimumGroup2](MMinimumGroup2)**<br />

	* **m1** - [Material](Material) <br />
	* **m2** - [Material](Material) <br />


* **[MSubtractGroup2](MSubtractGroup2)**<br />

	* **m1** - [Material](Material) <br />
	* **m2** - [Material](Material) <br />


* **[MBaselineOffset](MBaselineOffset)**<br />

	* **offset** - [Transform](Transform)\<double\> <br />
	* **m** - [Material](Material) <br />


* **[MBorder](MBorder)**<br />

	* **left** - double <br />
	* **top** - double <br />
	* **right** - double <br />
	* **bottom** - double <br />
	* **m** - [Material](Material) <br />


* **[MLet](MLet)**<br />

	* **name** - string <br />
	* **value** - [Material](Material) <br />
	* **scope** - [Material](Material) <br />


* **[MLetMany](MLetMany)**<br />

	* **items** - \[Pair\<string, [Material](Material)\>\] <br />
	* **scope** - [Material](Material) <br />


* **[MLetAvailable](MLetAvailable)**<br />

	* **name** - string <br />
	* **scope** - [Material](Material) <br />


* **[MAvailable](MAvailable)**<br />

	* **box** - [Material](Material) <br />
	* **avail** - [Material](Material) <br />


* **[MAlpha](MAlpha)**<br />
	See also MAvailable* helpers into material_gui.flow<br />

	* **alpha** - [Transform](Transform)\<double\> <br />
	* **m** - [Material](Material) <br />


* **[MCrop](MCrop)**<br />

	* **topleft** - [Transform](Transform)\<Point\> <br />
	* **widthHeight** - [Transform](Transform)\<WidthHeight\> <br />
	* **m** - [Material](Material) <br />


* **[MCropSize](MCropSize)**<br />

	* **s** - [Material](Material) <br />
	* **m** - [Material](Material) <br />


* **[MVisible](MVisible)**<br />
	Preserves the size when invisible<br />

	* **value** - [Transform](Transform)\<bool\> <br />
	* **m** - [Material](Material) <br />


* **[MShow](MShow)**<br />
	Destroys and reconstructs, and is 0 size when invisible<br />

	* **show** - [Transform](Transform)\<bool\> <br />
	* **m** - [Material](Material) <br />


* **[MIf](MIf)**<br />

	* **condition** - [Transform](Transform)\<bool\> <br />
	* **then** - [Material](Material) <br />
	* **elset** - [Material](Material) <br />


* **[MIfPreRender](MIfPreRender)**<br />
	Workaround for MIf to prerender inner stuff, use only in special cases<br />

	* **condition** - [Transform](Transform)\<bool\> <br />
	* **then** - [Material](Material) <br />
	* **elset** - [Material](Material) <br />
	* **sameSize** - bool <br />


* **[MIfLazy](MIfLazy)**<br />

	* **condition** - [Transform](Transform)\<bool\> <br />
	* **f** - (bool) -> [Material](Material) <br />


* **[MInteractive](MInteractive)**<br />

	* **interactivity** - \[[TInteractivity](TInteractivity)\] <br />
	* **form** - [Material](Material) <br />


* **[MCursor](MCursor)**<br />

	* **kind** - CursorShape2 <br />
	* **m** - [Material](Material) <br />


* **[MConstruct](MConstruct)**<br />

	* **constructors** - \[() -> () -> void\] <br />
	* **m** - [Material](Material) <br />


* **[MCreate2](MCreate2)**<br />

	* **current** - ref [Material](Material) <br />
	* **fn** - () -> [Material](Material) <br />


* **[MDispose](MDispose)**<br />

	* **disposers** - \[() -> void\] <br />
	* **m** - [Material](Material) <br />


* **[MTranslate](MTranslate)**<br />

	* **point** - [Transform](Transform)\<Point\> <br />
	* **form** - [Material](Material) <br />


* **[MRotate](MRotate)**<br />

	* **degree** - [Transform](Transform)\<double\> <br />
	* **mat** - [Material](Material) <br />


* **[MAttach](MAttach)**<br />

	* **ghost** - [Material](Material) <br />
	* **fn** - (TFormMetrics) -> [Material](Material) <br />


* **[MFixSize](MFixSize)**<br />
	Overrides logical size (doesn't effect display!). Use only in specific cases<br />

	* **m** - [Material](Material) <br />
	* **size** - [Material](Material) <br />


* **[MCenter](MCenter)**<br />

	* **m** - [Material](Material) <br />


* **[MCenterIn](MCenterIn)**<br />

	* **m** - [Material](Material) <br />
	* **box** - [Material](Material) <br />


* **[MCenterX](MCenterX)**<br />

	* **m** - [Material](Material) <br />


* **[MCenterY](MCenterY)**<br />

	* **m** - [Material](Material) <br />


* **[MCenterXIn](MCenterXIn)**<br />

	* **m** - [Material](Material) <br />
	* **box** - [Material](Material) <br />


* **[MCenterYIn](MCenterYIn)**<br />

	* **m** - [Material](Material) <br />
	* **box** - [Material](Material) <br />


* **[MCase](MCase)**<br />
	Render content which depends on available area.<br />
	Not very convenient in this signature, only use if you know what you're doing.<br />

	* **sizes** - \[[Material](Material)\] <br />
	* **m** - \[[Material](Material)\] <br />


* **[MScroll](MScroll)**<br />

	* **content** - [Material](Material) <br />
	* **box** - [Material](Material) <br />
	* **style** - \[[MScrollStyle](MScrollStyle)\] <br />


* **[MChart](MChart)**<br />
	<br />
	Line Chart<br />
	<br />
	[Google Charts | Line Chart](https://developers.google.com/chart/interactive/docs/gallery/linechart)<br />
	Heigth of the chart is calculated without title and subtitle height<br />
	Width of the chart is calculated with width of the legend which is 1/4 of the chart width<br />

	* **data** - MChartData <br />
	* **style** - \[[MChartStyle](MChartStyle)\] <br />


* **[MCheckBox](MCheckBox)**<br />
	<br />
	Switches, check boxes, sliders, text input<br />
	<br />
	Use MText with MBody style for normal text<br />
	[Material Guidelines | Checkbox](https://www.google.com/design/spec/components/selection-controls.html#selection-controls-checkbox)<br />

	* **caption** - [Material](Material) <br />
	* **value** - DynamicBehaviour\<bool\> <br />
	* **style** - \[[MCheckableStyle](MCheckableStyle)\] <br />


* **[MRadio](MRadio)**<br />
	[Material Guidelines | Radio Button](https://www.google.com/design/spec/components/selection-controls.html#selection-controls-radio-button)<br />
	use MRadios to create a group of MRadio at once<br />

	* **caption** - [Material](Material) <br />
	* **thisValue** - int <br />
	* **activeValue** - DynamicBehaviour\<int\> <br />
	* **style** - \[[MCheckableStyle](MCheckableStyle)\] <br />


* **[MSlider](MSlider)**<br />
	[Material Guidelines | Sliders](https://www.google.com/design/spec/components/sliders.html)<br />
	Value is within 0.0 - 1.0 by default<br />
	MWidth defines width of the slider itself, regardless of borders or icons. To define width of whole MSlider, wrap it into MAvailableWidth.<br />

	* **value** - DynamicBehaviour\<double\> <br />
	* **style** - \[[MSliderStyle](MSliderStyle)\] <br />


* **[MSwitchControl](MSwitchControl)**<br />
	[Material Guidelines | Switch Control](https://www.google.com/design/spec/components/selection-controls.html#selection-controls-switch)<br />

	* **value** - DynamicBehaviour\<bool\> <br />
	* **style** - \[[MSwitchControlStyle](MSwitchControlStyle)\] <br />


* **[MIconToggle](MIconToggle)**<br />
	[Material Guidelines | Toggle Buttons](https://www.google.com/design/spec/components/buttons.html#buttons-toggle-buttons)<br />

	* **icon** - string <br />
	* **style** - \[[MToggleStyle](MToggleStyle)\] <br />
	* **state** - \[[MToggleState](MToggleState)\] <br />


* **[MMutable](MMutable)**<br />

	* **m** - [Transform](Transform)\<[Material](Material)\> <br />


* **[MTooltip](MTooltip)**<br />
	<br />
	Tooltip, progress, misc<br />
	<br />
	[Material Guidelines | Tooltips](https://www.google.com/design/spec/components/tooltips.html)<br />

	* **box** - [Material](Material) <br />
	* **tooltip** - [Material](Material) <br />
		Content of the popup<br />
	* **style** - \[[MTooltipStyle](MTooltipStyle)\] <br />


* **[MToolbar](MToolbar)**<br />
	[Material Guidelines | Toolbars](https://www.google.com/design/spec/layout/structure.html#structure-toolbars)<br />
	You can add FAB to toolbar just passing it to style. Size of the toolbar stays same.<br />
	You can extend size of the toolbar or change its content by passing your Material to MToolbarContent.<br />

	* **expander** - DynamicBehaviour\<bool\> <br />
	* **title** - [Material](Material) <br />
	* **right** - \[[Material](Material)\] <br />
	* **style** - \[[MToolbarStyle](MToolbarStyle)\] <br />


* **[MAppStructure](MAppStructure)**<br />
	Inspects animation progress<br />
	<br />
	Application structure<br />
	<br />
	[Material Guidelines | Structure UI Regions](https://www.google.com/design/spec/layout/structure.html#structure-ui-regions)<br />

	* **parts** - \[[MLayoutPart](MLayoutPart)\] <br />
	* **style** - \[[MAppStyle](MAppStyle)\] <br />


* **[MSideNav](MSideNav)**<br />
	Helper for a common kind of left-hand side nav bar<br />

	* **head** - [MSNHead](MSNHead) <br />
	* **list** - [Material](Material) <br />
	* **expander** - [Transform](Transform)\<bool\> <br />
	* **style** - \[[MSideNavStyle](MSideNavStyle)\] <br />


* **[MCard](MCard)**<br />
	<br />
	Cards<br />
	<br />
	[Material Guidelines | Cards](https://www.google.com/design/spec/components/cards.html)<br />

	* **blocks** - \[[MCardBlock](MCardBlock)\] <br />
	* **style** - \[[MCardStyle](MCardStyle)\] <br />
	* **state** - \[[MButtonState](MButtonState)\] <br />


* **[MExpander](MExpander)**<br />
	Displays the header. When expanded, displays the details<br />
	[Material Guidelines | Expansion Panels](https://www.google.com/design/spec/components/expansion-panels.html#)<br />

	* **header** - [Material](Material) <br />
	* **details** - () -> [Material](Material) <br />
	* **expander** - DynamicBehaviour\<bool\> <br />
	* **style** - \[[MExpanderStyle](MExpanderStyle)\] <br />


* **[MAnimatedExpander](MAnimatedExpander)**<br />

	* **content** - [Material](Material) <br />
	* **expanded** - [Transform](Transform)\<bool\> <br />
	* **style** - \[[MAnimatedExpanderStyle](MAnimatedExpanderStyle)\] <br />


* **[MMenu](MMenu)**<br />
	<br />
	Menu<br />
	<br />
	[Material Guidelines | Menus](https://www.google.com/design/spec/components/menus.html)<br />
	When button is MTextButton or MIconButton MOpenMenu is created automatically, in other cases<br />
	you should handle menu opening yourself.<br />
	<br />
	You can handle onClick actions from whole menu with item id as parameter using MOnListClick or<br />
	separately for each menu item using MOnClick. Same goes for MSubMenu.<br />

	* **button** - [Material](Material) <br />
	* **items** - \[[MMenuLine](MMenuLine)\] <br />
	* **style** - \[[MMenuStyle](MMenuStyle)\] <br />


* **[MDynamicMenu](MDynamicMenu)**<br />

	* **button** - [Material](Material) <br />
	* **items** - [Transform](Transform)\<\[[MMenuLine](MMenuLine)\]\> <br />
	* **style** - \[[MMenuStyle](MMenuStyle)\] <br />


* **[MDropDownMenu](MDropDownMenu)**<br />
	Helper for dropdown like MMenu<br />

	* **items** - \[[MDropDownMenuLine](MDropDownMenuLine)\] <br />
	* **current** - DynamicBehaviour\<int\> <br />
	* **style** - \[[MDropDownMenuStyle](MDropDownMenuStyle)\] <br />


* **[MMenuPanel](MMenuPanel)**<br />
	Menu panel that takes full width.<br />

	* **items** - \[[Material](Material)\] <br />
	* **style** - \[[MMenuPanelStyle](MMenuPanelStyle)\] <br />


* **[MGridList](MGridList)**<br />
	<br />
	Grid List<br />
	<br />
	[Material Guidelines | Grid List](https://material.io/guidelines/components/grid-lists.html)<br />
	A grid list consists of a repeated pattern of cells arrayed in a vertical and horizontal layout.<br />
	Grid lists are best used on similar data types. They help improve the visual comprehension of the content they contain.<br />

	* **cells** - [Transform](Transform)\<\[MGridListCell\]\> <br />
	* **style** - \[[MGridListStyle](MGridListStyle)\] <br />


* **[MFlexibleGrid](MFlexibleGrid)**<br />

	* **items** - [Transform](Transform)\<\[[Material](Material)\]\> <br />
	* **style** - \[[MFlexibleGridStyle](MFlexibleGridStyle)\] <br />


* **[MDynamicGrid](MDynamicGrid)**<br />

	* **items** - [Transform](Transform)\<\[[Material](Material)\]\> <br />
	* **style** - \[[MDynamicGridStyle](MDynamicGridStyle)\] <br />


* **[MTree](MTree)**<br />

	* **children** - [Transform](Transform)\<\[MTreeNode\<typevariable ?\>\]\> <br />
	* **style** - \[[MTreeStyle](MTreeStyle)\] <br />


* **[MEllipsis](MEllipsis)**<br />

	* **full** - [Material](Material) <br />
	* **size** - [Material](Material) <br />
	* **style** - \[[MEllipsisStyle](MEllipsisStyle)\] <br />


* **[MEllipsisText](MEllipsisText)**<br />
	Displays the given text in the available area<br />

	* **text** - string <br />
	* **style** - \[[MEllipsisTextStyle](MEllipsisTextStyle)\] <br />


* **[MSplitter](MSplitter)**<br />
	<br />
	Splitter<br />
	<br />
	[Material Guidelines | Split Screen](https://www.google.com/design/spec/layout/split-screen.html)<br />

	* **m1** - [Material](Material) <br />
	* **m2** - [Material](Material) <br />
	* **size** - [Material](Material) <br />
	* **style** - \[[MSplitterStyle](MSplitterStyle)\] <br />


* **[MShadow](MShadow)**<br />
	Adds a shadow to reflect the z-order as specified in<br />
	[Material Guidelines | Elevation Shadows](https://www.google.com/design/spec/what-is-material/elevation-shadows.html)<br />
	z is between 0.0 (no shade) to 24.0<br />

	* **z** - [Transform](Transform)\<double\> <br />
	* **m** - [Material](Material) <br />


* **[MShadowShape](MShadowShape)**<br />

	* **z** - [Transform](Transform)\<double\> <br />
	* **m** - [Material](Material) <br />
	* **shape** - [ShadowShape](ShadowShape) <br />


* **[MZoom](MZoom)**<br />

	* **content** - [Material](Material) <br />
	* **container** - [Material](Material) <br />
	* **keepAspect** - bool <br />


* **[MZoomToFill](MZoomToFill)**<br />

	* **content** - [Material](Material) <br />
	* **container** - [Material](Material) <br />
	* **crop** - bool <br />


* **[MScale](MScale)**<br />

	* **factor** - [Transform](Transform)\<Factor\> <br />
	* **m** - [Material](Material) <br />


* **[MDebug](MDebug)**<br />
	Draws rectangles : actual size - given color, minimum size - blue, maximum size - green, available space from parent - red, baseline - black line<br />
	For special cases see MDebug* into material_gui.flow<br />

	* **c** - int <br />
	* **box** - [Material](Material) <br />


* **[MSize](MSize)**<br />
	Deprecated. Use MFixSize instead of MSize.<br />

	* **size** - [Material](Material) <br />
	* **m** - [Material](Material) <br />


* **[MSizeOf](MSizeOf)**<br />

	* **m** - [Material](Material) <br />


* **[MMovable](MMovable)**<br />

	* **target** - [Material](Material) <br />
	* **movableArea** - [Material](Material) <br />
	* **style** - \[[MMovableStyle](MMovableStyle)\] <br />


* **[MResizable](MResizable)**<br />
	Scales to available area for WidthHeight(-1., -1.)<br />

	* **content** - [Material](Material) <br />
	* **style** - \[[MResizableStyle](MResizableStyle)\] <br />


* **[MDraggable](MDraggable)**<br />
	Use MDragDrop instead of MDraggable and MDropSpot<br />
	MDraggable and MDropSpot are left here for backward compatibility<br />

	* **id** - int <br />
	* **stationary** - [Material](Material) <br />
	* **style** - \[[MDragStyle](MDragStyle)\] <br />


* **[MDropSpot](MDropSpot)**<br />

	* **onHover** - DynamicBehaviour\<int\> <br />
	* **onDrop** - DynamicBehaviour\<int\> <br />
	* **dropTropic** - [Material](Material) <br />


* **[MDropSpot2](MDropSpot2)**<br />

	* **onHover** - DynamicBehaviour\<int\> <br />
	* **onDrop** - DynamicBehaviour\<int\> <br />
	* **dropTropic** - [Material](Material) <br />
	* **handle** - bool <br />


* **[MNavigation](MNavigation)**<br />

	* **list** - \[[MNavigationM](MNavigationM)\] <br />
	* **style** - \[[MNavigationStyle](MNavigationStyle)\] <br />


* **[MImageMap](MImageMap)**<br />
	Similar to HTML imagemap: Polygons defining areas. Click to change to the current one<br />

	* **picture** - [Tropic](Tropic) <br />
	* **areas** - \[MArea\] <br />
	* **current** - DynamicBehaviour\<int\> <br />
	* **style** - \[[MImageMapStyle](MImageMapStyle)\] <br />


* **[MMask](MMask)**<br />

	* **content** - [Material](Material) <br />
	* **mask** - [Material](Material) <br />


* **[MPicture](MPicture)**<br />

	* **picURL** - string <br />
	* **style** - \[[MPictureStyle](MPictureStyle)\] <br />


* **[MExplicitTheme](MExplicitTheme)**<br />
	Set a specific theme for the target<br />

	* **target** - [Material](Material) <br />
	* **light** - [Transform](Transform)\<bool\> <br />
	* **state** - \[[MComponentGroupState](MComponentGroupState)\] <br />


* **[MChip](MChip)**<br />
	true by default for actions <= 3<br />
	<br />
	Chips<br />
	<br />
	[Material Guidelines | Chips](https://material.google.com/components/chips.html)<br />

	* **title** - string <br />
	* **style** - \[[MChipStyle](MChipStyle)\] <br />


* **[MScaleAvailable](MScaleAvailable)**<br />
	Scales available space<br />

	* **factor** - [Transform](Transform)\<Factor\> <br />
	* **m** - [Material](Material) <br />


* **[MShift](MShift)**<br />

	* **m** - [Material](Material) <br />
	* **distance** - [Material](Material) <br />


* **[MComponentGroup](MComponentGroup)**<br />

	* **content** - [Material](Material) <br />
	* **state** - \[[MComponentGroupState](MComponentGroupState)\] <br />


* **[MComponentGroupMutable](MComponentGroupMutable)**<br />

	* **content** - [Transform](Transform)\<[Material](Material)\> <br />
	* **state** - \[[MComponentGroupState](MComponentGroupState)\] <br />


* **[MDynamicList](MDynamicList)**<br />

	* **items** - [Transform](Transform)\<\[[MListLine](MListLine)\]\> <br />
	* **style** - \[[MDynamicListStyle](MDynamicListStyle)\] <br />
	* **state** - \[[MDynamicListState](MDynamicListState)\] <br />


* **[MDynamicTabs](MDynamicTabs)**<br />

	* **tabs** - [Transform](Transform)\<\[MTab\]\> <br />
	* **selected** - DynamicBehaviour\<int\> <br />
		Id of the currently selected tab<br />
	* **style** - \[[MTabsStyle](MTabsStyle)\] <br />


* **[MFullWindow](MFullWindow)**<br />

	* **fw** - DynamicBehaviour\<bool\> <br />
	* **m** - [Material](Material) <br />


* **[MFullScreen](MFullScreen)**<br />

	* **fs** - DynamicBehaviour\<bool\> <br />
	* **m** - [Material](Material) <br />


* **[MSwipe](MSwipe)**<br />

	* **content** - [Material](Material) <br />
	* **state** - \[[MSwipeState](MSwipeState)\] <br />


* **[MGetManager](MGetManager)**<br />

	* **fn** - (MaterialManager) -> [Material](Material) <br />


* **[MGetFocusGroup](MGetFocusGroup)**<br />

	* **fn** - (MFocusGroup) -> [Material](Material) <br />


* **[MGetMaterial2Tropic](MGetMaterial2Tropic)**<br />

	* **fn** - (([Material](Material), MFocusGroup) -> [Tropic](Tropic)) -> [Material](Material) <br />


* **[MAccess](MAccess)**<br />

	* **prop** - \[[FAccessProperty](FAccessProperty)\] <br />
	* **m** - [Material](Material) <br />


* **[MPositionScale](MPositionScale)**<br />

	* **positionScale** - DynamicBehaviour\<PositionScale\> <br />
	* **m** - [Material](Material) <br />


* **[MRealHTML](MRealHTML)**<br />

	* **url** - string <br />
	* **wh** - [Transform](Transform)\<WidthHeight\> <br />
	* **style** - \[RealHTMLStyle\] <br />


* **[MVideoPlayer](MVideoPlayer)**<br />
	Supports YouTube and Vimeo links (creates iframe instead of video)<br />

	* **filename** - string <br />
	* **wh** - [Transform](Transform)\<WidthHeight\> <br />
	* **style** - \[[MVideoPlayerStyle](MVideoPlayerStyle)\] <br />


* **[MFilter](MFilter)**<br />

	* **filters** - \[Filters\] <br />
	* **m** - [Material](Material) <br />


* **[MBottomNav](MBottomNav)**<br />
	<br />
	Bottom Navigation<br />
	<br />
	[Material Guidelines | Bottom Navigation](https://www.google.com/design/spec/components/bottom-navigation.html)<br />

	* **actions** - \[MBottomNavAction\] <br />
	* **style** - \[[MBottomNavStyle](MBottomNavStyle)\] <br />
	* **selected** - DynamicBehaviour\<int\> <br />
	* **expander** - DynamicBehaviour\<bool\> <br />


* **[MDragDrop](MDragDrop)**<br />
	3px by default<br />
	Draggable and DropSpot in one<br />

	* **id** - [Transform](Transform)\<int\> <br />
	* **content** - [Material](Material) <br />
	* **style** - \[[MDragDropStyle](MDragDropStyle)\] <br />


* **[MTransformTAcc](MTransformTAcc)**<br />
	<br />
	Helpers for implementing custom elements<br />
	<br />

	* **fn** - (**tropic2acc** - (**mat** - [Material](Material), **parentInfo** - TParentInfo, **sheet** - Stylesheet, **metricsOnly** - bool) -> TAcc, **parentInfo** - TParentInfo, **sheet** - Stylesheet, **metricsOnly** - bool) -> TAcc <br />


* **[MStepper](MStepper)**<br />
	<br />
	A wizard-like stepper<br />
	<br />
	[Material Guidelines | Steppers](https://www.google.com/design/spec/components/steppers.html#)<br />

	* **steps** - \[MStep\] <br />
	* **selectedId** - DynamicBehaviour\<int\> <br />
	* **type** - [MStepperType](MStepperType) <br />
	* **style** - \[[MStepperStyle](MStepperStyle)\] <br />


* **[MCarousel](MCarousel)**<br />
	<br />
	Carousel<br />
	<br />

	* **contents** - \[MCarouselContent\] <br />
	* **activeIdx** - DynamicBehaviour\<int\> <br />
	* **style** - \[[MCarouselStyle](MCarouselStyle)\] <br />


* **[MFrame](MFrame)**<br />

	* **margin** - double <br />
	* **radius** - double <br />
	* **style** - \[[TGraphicsStyle](TGraphicsStyle)\] <br />
	* **box** - [Material](Material) <br />


* **[MRawButton](MRawButton)**<br />
	Use MComponent instead of MRawButton<br />
	MRawButton is left here for backward compatibility<br />

	* **normal** - [Material](Material) <br />
	* **hover** - [Material](Material) <br />
	* **pressed** - [Material](Material) <br />
	* **disabled** - [Material](Material) <br />
	* **shortcut** - string <br />
	* **style** - \[TButtonStyle\] <br />
	* **state** - \[[MRawButtonState](MRawButtonState)\] <br />


* **[MDynamicParagraph](MDynamicParagraph)**<br />
	MParagraphDynamic has unlimited width and behaves like filler. You can restrict width by MWidth style.<br />

	* **text** - [Transform](Transform)\<string\> <br />
	* **style** - \[[MParagraphStyle](MParagraphStyle)\] <br />


* **[MTextInput](MTextInput)**<br />
	Be sure to make the width a multiple of 8<br />
	If width < 0, takes all available width<br />

	* **content** - DynamicBehaviour\<string\> <br />
	* **style** - \[[MTextInputStyle](MTextInputStyle)\] <br />
	* **state** - \[[MTextInputState](MTextInputState)\] <br />


* **[MSmallEditDialog](MSmallEditDialog)**<br />
	[Material Guidelines | Data Table Interactions](https://material.io/guidelines/components/data-tables.html#data-tables-interaction)<br />
	Text input with edit popup. Intended for usage inside MDataTable.<br />

	* **content** - DynamicBehaviour\<string\> <br />
	* **style** - \[[MTextInputStyle](MTextInputStyle)\] <br />
	* **state** - \[[MTextInputState](MTextInputState)\] <br />


* **[MDynamicDataTable](MDynamicDataTable)**<br />

	* **columns** - \[MColumnDynamic\] <br />
	* **rows** - [Transform](Transform)\<\[\[[Material](Material)\]\]\> <br />
	* **style** - \[[MDataTableStyle](MDataTableStyle)\] <br />


* **[MAutoComplete](MAutoComplete)**<br />
	[Material Guidelines | Auto Complete Text Field](https://www.google.com/design/spec/components/text-fields.html#text-fields-auto-complete-text-field)<br />

	* **content** - DynamicBehaviour\<string\> <br />
	* **dictionaries** - \[string\] <br />
	* **style** - \[[MAutoCompleteStyle](MAutoCompleteStyle)\] <br />
	* **state** - \[[MTextInputState](MTextInputState)\] <br />


* **[MTweak](MTweak)**<br />

	* **style** - \[[TTweakStyle](TTweakStyle)\] <br />
	* **content** - [Material](Material) <br />
	* **size** - [Material](Material) <br />


* **[MMouseDownAround](MMouseDownAround)**<br />

	* **point** - Maybe\<DynamicBehaviour\<Point\>\> <br />
	* **down** - DynamicBehaviour\<bool\> <br />
	* **hover** - DynamicBehaviour\<bool\> <br />
	* **onClick** - () -> void <br />
	* **m** - [Material](Material) <br />


* **[MClickable](MClickable)**<br />
	<br />
	Click helpers<br />
	<br />
	Sends down events to lower z-order elements.<br />

	* **m** - [Material](Material) <br />
	* **onClick** - () -> void <br />


* **[MComponent](MComponent)**<br />

	* **state** - \[[MButtonState](MButtonState)\] <br />
	* **fn** - (**focus** - MFocus) -> [Material](Material) <br />


* **[MReorderGrids](MReorderGrids)**<br />

	* **items** - \[\[MReorderItem\]\] <br />
	* **order** - DynamicBehaviour\<\[\[int\]\]\> <br />
	* **style** - \[\[[MReorderGridStyle](MReorderGridStyle)\]\] <br />
	* **fn** - (\[[Material](Material)\]) -> [Material](Material) <br />


* **[MReorderGrid](MReorderGrid)**<br />
	Drop spot is always above the hovered line. Intended for using into MList to prevent "gluing" of lines<br />

	* **items** - \[MReorderItem\] <br />
	* **order** - DynamicBehaviour\<\[int\]\> <br />
	* **style** - \[[MReorderGridStyle](MReorderGridStyle)\] <br />


* **[MDynamicGroup2](MDynamicGroup2)**<br />

	* **stackChanges** - DynamicBehaviour\<\[[MGroupChange](MGroupChange)\]\> <br />
	* **currentStack** - ref \[[Material](Material)\] <br />
	* **combiner** - [TCombiner](TCombiner) <br />


* **[MInspect](MInspect)**<br />
	Inspects metrics of m. See MAttach* helpers into material_gui also.<br />

	* **inspectors** - \[[TInspector](TInspector)\] <br />
	* **m** - [Material](Material) <br />


* **[MBackdrop](MBackdrop)**<br />

	* **header** - [Material](Material) <br />
	* **content** - [Material](Material) <br />
	* **style** - \[[MBackdropStyle](MBackdropStyle)\] <br />


* **[Tropic](Tropic)**<br />

