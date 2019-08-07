## Flow Wiki<br />

### **Tropic**<br />

Tropic types<br />

* **TPositionScale**<br />

	* **positionScale** - DynamicBehaviour\<PositionScale\> <br />
	* **t** - [Tropic](Tropic) <br />


* **TEmpty**<br />
	Practically exact copies of Form<br />



* **TText**<br />

	* **text** - string <br />
	* **style** - \[[TCharacterStyle](TCharacterStyle)\] <br />


* **TParagraph**<br />

	* **text** - [Transform](Transform)\<string\> <br />
	* **style** - \[[TParagraphStyle](TParagraphStyle)\] <br />


* **TGraphics**<br />

	* **path** - \[StaticGraphicOp\] <br />
	* **style** - \[[TGraphicsStyle](TGraphicsStyle)\] <br />


* **TPicture**<br />

	* **url** - string <br />
	* **style** - \[[TPictureStyle](TPictureStyle)\] <br />


* **TRealHTML**<br />
	Keep aspect ratio while scaling to TPictureSize<br />
	TODO: Consider to restructure these:<br />
	TCamera(filename : string, parameters : [RecordParameter], listeners: [RecordStreamEvent], controls: [RecordControl]);<br />
	TVideo(filename : string, parameters : [VideoParameter], listeners: [VideoStreamEvent], controls: [VideoControl]);<br />

	* **url** - string <br />
	* **wh** - [Transform](Transform)\<WidthHeight\> <br />
	* **style** - \[RealHTMLStyle\] <br />


* **TVideo**<br />

	* **filename** - string <br />
	* **wh** - DynamicBehaviour\<WidthHeight\> <br />
	* **style** - \[[FVideoStyle](FVideoStyle)\] <br />


* **TBorder**<br />
	Recursive Forms, modelled after Form with small adjustments<br />

	* **left** - double <br />
	* **top** - double <br />
	* **right** - double <br />
	* **bottom** - double <br />
	* **form** - [Tropic](Tropic) <br />


* **TTranslate**<br />

	* **point** - [Transform](Transform)\<Point\> <br />
	* **form** - [Tropic](Tropic) <br />


* **TScale**<br />

	* **factor** - [Transform](Transform)\<Factor\> <br />
	* **form** - [Tropic](Tropic) <br />


* **TRotate**<br />

	* **degree** - [Transform](Transform)\<double\> <br />
	* **form** - [Tropic](Tropic) <br />


* **TAlpha**<br />

	* **alpha** - [Transform](Transform)\<double\> <br />
	* **form** - [Tropic](Tropic) <br />


* **TVisible**<br />
	The tropic is NOT destroyed/reconstructed when 'visible' becomes false/true for performance, only hidden.<br />
	See TShow in tropic_gui.flow if you want it to be destroyed and reconstructed.<br />

	* **visible** - [Transform](Transform)\<bool\> <br />
	* **tropic** - [Tropic](Tropic) <br />


* **TMask**<br />

	* **main** - [Tropic](Tropic) <br />
	* **mask** - [Tropic](Tropic) <br />


* **TFilter**<br />

	* **filters** - \[Filters\] <br />
	* **form** - [Tropic](Tropic) <br />


* **TCursor**<br />

	* **kind** - CursorShape2 <br />
	* **form** - [Tropic](Tropic) <br />


* **TCrop**<br />

	* **topleft** - [Transform](Transform)\<Point\> <br />
	* **widthHeight** - [Transform](Transform)\<WidthHeight\> <br />
	* **form** - [Tropic](Tropic) <br />


* **TAccess**<br />

	* **properties** - \[[FAccessProperty](FAccessProperty)\] <br />
	* **form** - [Tropic](Tropic) <br />


* **TInteractive**<br />

	* **interactivity** - \[[TInteractivity](TInteractivity)\] <br />
	* **form** - [Tropic](Tropic) <br />


* **TBaselineOffset**<br />
	TODO: Introduce more events here<br />
	MouseWheel, FineGrainMouseWheel - join these to one<br />
	PinchGesture - We have some wrappers for these gestures to make them more robust. See ui/gestures.flow<br />
	SwipeGesture,<br />
	Add the offset to the baseline<br />

	* **offset** - [Transform](Transform)\<double\> <br />
	* **tropic** - [Tropic](Tropic) <br />


* **TFullWindow**<br />
	Provides a way to get a Tropic as full window<br />
	You cannot start with fullscreen on<br />

	* **fullwindow** - DynamicBehaviour\<bool\> <br />
	* **tropic** - [Tropic](Tropic) <br />


* **TForm**<br />
	An escape hatch to include a Form in Tropic, which gets 0 available. The size is defined by Form.<br />

	* **form** - Form <br />


* **TFormIn**<br />
	An escape hatch to include a Form in Tropic. Will get available as defined by the box. Size is defined by the box.<br />

	* **form** - Form <br />
	* **box** - [Tropic](Tropic) <br />


* **TFormAvailable**<br />
	An escape hatch to include a Form in Tropic. Will get available as defined by the box. Size is defined by the form.<br />

	* **form** - Form <br />
	* **box** - [Tropic](Tropic) <br />


* **TFForm**<br />

	* **fform** - [FForm](FForm) <br />
	* **metrics** - TFormMetrics <br />


* **TSFForm**<br />

	* **fform** - SFForm <br />
	* **metrics** - TFormMetrics <br />


* **TMutable**<br />

	* **tropic** - [Transform](Transform)\<[Tropic](Tropic)\> <br />


* **TIf**<br />

	* **condition** - [Transform](Transform)\<bool\> <br />
	* **then** - [Tropic](Tropic) <br />
	* **elset** - [Tropic](Tropic) <br />


* **TCase**<br />
	Picks the best case based on how much space is available.<br />
	The sizes define the ideal size range for the correspond case.<br />
	The length of the sizes has to match the cases.<br />
	The sizes should reflect the minimum and maximum box that is useful the corresponding case.<br />
	Example: If we have a small version of a UI that does not require more than 100x100 pixels,<br />
	and then a bigger one, we can do this to automatically choose the best one based on the<br />
	available space:<br />
	TCase( [ TFixed(100.0, 100.), TGroup2(TFixed(100.0, 100.0), TFillXY())], [ small, big ] )<br />

	* **sizes** - \[[Tropic](Tropic)\] <br />
	* **cases** - \[[Tropic](Tropic)\] <br />


* **TConstruct**<br />

	* **constructors** - \[() -> () -> void\] <br />
	* **tropic** - [Tropic](Tropic) <br />


* **TCreate2**<br />

	* **current** - ref [Tropic](Tropic) <br />
	* **fn** - () -> [Tropic](Tropic) <br />


* **TDispose**<br />

	* **disposers** - \[() -> void\] <br />
	* **tropic** - [Tropic](Tropic) <br />


* **TGroup2**<br />
	Place boxes on top of each other at the top, left corner<br />

	* **box1** - [Tropic](Tropic) <br />
	* **box2** - [Tropic](Tropic) <br />


* **TCols2**<br />
	Place boxes next to each other such that they are top aligned<br />

	* **box1** - [Tropic](Tropic) <br />
	* **box2** - [Tropic](Tropic) <br />


* **TBaselineCols2**<br />
	Place boxes next to each other, aligning their baselines<br />

	* **box1** - [Tropic](Tropic) <br />
	* **baseline** - [Tropic](Tropic) <br />


* **TLines2**<br />
	Place boxes on top of each others such that they are left aligned<br />

	* **box1** - [Tropic](Tropic) <br />
	* **box2** - [Tropic](Tropic) <br />


* **TBaselineLines2**<br />
	Place boxes on top of each others such that they are left aligned and keeps baseline of the first box<br />

	* **box1** - [Tropic](Tropic) <br />
	* **box2** - [Tropic](Tropic) <br />


* **TAvailable**<br />
	Define how much space fillers have to work with in this box. If the box is physically larger than maxsize, the box will win.<br />

	* **content** - [Tropic](Tropic) <br />
	* **maxsize** - [Tropic](Tropic) <br />


* **TTweak**<br />
	Powerful manipulation with resizing, cropping, alignment.<br />
	Pass TEmpty to size if you want to align content to its metrics (useful for content snapping without any other form).<br />

	* **style** - \[[TTweakStyle](TTweakStyle)\] <br />
	* **content** - [Tropic](Tropic) <br />
	* **size** - [Tropic](Tropic) <br />


* **TZoomFill**<br />
	Do not use directly - this part is handled by trender.<br />

	* **box** - [Tropic](Tropic) <br />


* **TFillX**<br />
	Grow maximally in the width<br />



* **TFillY**<br />
	Grow maximally in the height<br />



* **TRounded**<br />
	A rounded rectangle that is as big as the size metrics<br />

	* **nw** - double <br />
	* **ne** - double <br />
	* **lw** - double <br />
	* **le** - double <br />
	* **style** - \[[TGraphicsStyle](TGraphicsStyle)\] <br />
	* **size** - [Tropic](Tropic) <br />


* **TScrollable**<br />
	If content is smaller than maxbox, the content size wins. The content gets the fill size from maxbox<br />
	[--Explain--] Could we remove this, as we already have tscroll.flow? Or probably just mark this as DEPRECATED or something like that<br />

	* **content** - [Tropic](Tropic) <br />
	* **maxbox** - [Tropic](Tropic) <br />
	* **style** - ScrollableStyle <br />
	* **state** - \[[TScrollableState](TScrollableState)\] <br />


* **TAttach**<br />
	Given a ghost, that defines resizing behaviour, construct a tropic with access to the metrics of the ghost.<br />
	The size is given by the maximum of the ghost and the result.<br />

	* **ghost** - [Tropic](Tropic) <br />
	* **fn** - (TFormMetrics) -> [Tropic](Tropic) <br />


* **TSize**<br />
	Overrides the size<br />

	* **size** - [Tropic](Tropic) <br />
	* **form** - [Tropic](Tropic) <br />


* **TSizeOf**<br />
	Retrieves size of trpoic<br />

	* **content** - [Tropic](Tropic) <br />


* **TCropSize**<br />
	Like Crop, except it only crops the size, and not any position<br />

	* **size** - [Tropic](Tropic) <br />
	* **form** - [Tropic](Tropic) <br />


* **TShift**<br />
	Moves a tropic the distance, so that the size of the distance is placed at 0,0 in the form.<br />
	The size comes from the form. Size is taken from form as is.<br />

	* **form** - [Tropic](Tropic) <br />
	* **distance** - [Tropic](Tropic) <br />


* **TMinimumGroup2**<br />
	The smallest of two tropics<br />

	* **t1** - [Tropic](Tropic) <br />
	* **t2** - [Tropic](Tropic) <br />


* **TSubtractGroup2**<br />
	Size is t1 - t2<br />

	* **t1** - [Tropic](Tropic) <br />
	* **t2** - [Tropic](Tropic) <br />


* **TDebug**<br />
	Debug a tropic - size is the given color, minimum size is blue rectangle, maximum size is green rectangle<br />
	how much space do we get from the parent - red<br />

	* **color** - int <br />
	* **b** - [Tropic](Tropic) <br />


* **TLet**<br />
	Define a named value in the given scope. This can be used with TDisplay and TGhost.<br />
	Notice TGhost only works if the named thing is displayed.<br />

	* **name** - string <br />
	* **value** - [Tropic](Tropic) <br />
	* **scope** - [Tropic](Tropic) <br />


* **TLetAvailable**<br />
	Works the same as TLet, only takes available as its value.<br />

	* **name** - string <br />
	* **scope** - [Tropic](Tropic) <br />


* **TNamespace**<br />
	Use clean namespace. Inner TLet names won't override any outer TLet and vice versa.<br />
	Inner TDisplay, TGhost, TGhostMin won't see any outer TLet and vice versa.<br />

	* **tropic** - [Tropic](Tropic) <br />


* **TDisplay**<br />
	Displays the named value as defined by TLet.<br />

	* **name** - string <br />


* **TGhost**<br />
	Constructs an empty box with the same metrics as the named value. Notice this only works if the named value is TDisplayed<br />

	* **name** - string <br />


* **TGhostMin**<br />
	Constructs an empty box with the same minimum metrics as the named value. Notice this only works if the named value is TDisplayed<br />

	* **name** - string <br />


* **TTag**<br />
	Tag this Tropic so that we can find the position with trenderManager later<br />

	* **tag** - int <br />
	* **t** - [Tropic](Tropic) <br />


* **TTag2**<br />

	* **setfn** - (**fn** - () -> TransformMatrix) -> void <br />
	* **t** - [Tropic](Tropic) <br />


* **TInspect**<br />
	Inspects metrics of t. See TAttach* helpers into tropic_gui also.<br />

	* **inspectors** - \[[TInspector](TInspector)\] <br />
	* **t** - [Tropic](Tropic) <br />


* **TOverride**<br />
	Overrides metrics of t.<br />

	* **overriders** - \[[TOverrider](TOverrider)\] <br />
	* **t** - [Tropic](Tropic) <br />


* **TCssBlock**<br />

	* **style** - \[[TCssStyle](TCssStyle)\] <br />
	* **tropic** - [Tropic](Tropic) <br />


* **TNative**<br />

	* **fn** - (**maxX** - [Transform](Transform)\<double\>, **maxY** - [Transform](Transform)\<double\>) -> TAcc <br />


* **TransformTAcc**<br />

	* **fn** - (**tropic2acc** - (**t** - [Tropic](Tropic), **parentInfo** - TParentInfo, **sheet** - Stylesheet, **metricsOnly** - bool) -> TAcc, **parentInfo** - TParentInfo, **sheet** - Stylesheet, **metricsOnly** - bool) -> TAcc <br />


* **TDynamicGroup2**<br />

	* **stackChanges** - DynamicBehaviour\<\[[TGroupChange](TGroupChange)\]\> <br />
	* **currentStack** - ref \[[Tropic](Tropic)\] <br />
	* **combiner** - [TCombiner](TCombiner) <br />


