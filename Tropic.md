## Flow Wiki<br />

### **Tropic**<br />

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

* **TFixed** -> [Tropic](Tropic)<br />
	A fixed size, empty block<br />
	* **width** : double<br />
	* **height** : double<br />

* **TBorder4** -> [Tropic](Tropic)<br />
	TBorder with equal borders on all 4 sides<br />
	* **border** : double<br />
	* **t** : [Tropic](Tropic)<br />

* **TSized** -> [Tropic](Tropic)<br />
	A block of given size<br />
	* **size** : [Transform](Transform)\<WidthHeight\><br />

* **TSizedWidth** -> [Tropic](Tropic)<br />
	A block of given size with constant height or width<br />
	* **width** : [Transform](Transform)\<double\><br />
	* **height** : double<br />

* **TSizedHeight** -> [Tropic](Tropic)<br />
	* **width** : double<br />
	* **height** : [Transform](Transform)\<double\><br />

* **TSizedWidthHeight** -> [Tropic](Tropic)<br />
	* **width** : [Transform](Transform)\<double\><br />
	* **height** : [Transform](Transform)\<double\><br />

* **TSizedX** -> [Tropic](Tropic)<br />
	* **width** : [Transform](Transform)\<double\><br />

* **TSizedY** -> [Tropic](Tropic)<br />
	* **height** : [Transform](Transform)\<double\><br />

* **TAttachBox** -> [Tropic](Tropic)<br />
	Bunch of helpers to inspect sizes. Consider using TInspect also.<br />
	* **t** : [Tropic](Tropic)<br />
	* **box** : DynamicBehaviour\<WidthHeight\><br />

* **TAttachWidth** -> [Tropic](Tropic)<br />
	* **t** : [Tropic](Tropic)<br />
	* **width** : DynamicBehaviour\<double\><br />

* **TAttachHeight** -> [Tropic](Tropic)<br />
	* **t** : [Tropic](Tropic)<br />
	* **height** : DynamicBehaviour\<double\><br />

* **TAttachWidthHeight** -> [Tropic](Tropic)<br />
	* **t** : [Tropic](Tropic)<br />
	* **width** : DynamicBehaviour\<double\><br />
	* **height** : DynamicBehaviour\<double\><br />

* **TAttachAvailable** -> [Tropic](Tropic)<br />
	* **t** : [Tropic](Tropic)<br />
	* **box** : DynamicBehaviour\<WidthHeight\><br />

* **TAttachAvailableWidth** -> [Tropic](Tropic)<br />
	* **t** : [Tropic](Tropic)<br />
	* **width** : DynamicBehaviour\<double\><br />

* **TAttachAvailableHeight** -> [Tropic](Tropic)<br />
	* **t** : [Tropic](Tropic)<br />
	* **height** : DynamicBehaviour\<double\><br />

* **TAttachAvailableWidthHeight** -> [Tropic](Tropic)<br />
	* **t** : [Tropic](Tropic)<br />
	* **width** : DynamicBehaviour\<double\><br />
	* **height** : DynamicBehaviour\<double\><br />

* **TAttachBox2** -> [Tropic](Tropic)<br />
	Inspects t, draws content<br />
	* **t** : [Tropic](Tropic)<br />
	* **box** : DynamicBehaviour\<WidthHeight\><br />
	* **content** : [Tropic](Tropic)<br />

* **TAttachWidth2** -> [Tropic](Tropic)<br />
	* **t** : [Tropic](Tropic)<br />
	* **width** : DynamicBehaviour\<double\><br />
	* **content** : [Tropic](Tropic)<br />

* **TAttachHeight2** -> [Tropic](Tropic)<br />
	* **t** : [Tropic](Tropic)<br />
	* **height** : DynamicBehaviour\<double\><br />
	* **content** : [Tropic](Tropic)<br />

* **TAttachMinWidth** -> [Tropic](Tropic)<br />
	Special cases to inspect<br />
	* **t** : [Tropic](Tropic)<br />
	* **minWidth** : DynamicBehaviour\<double\><br />

* **TAttachBoxThrottle** -> [Tropic](Tropic)<br />
	* **t** : [Tropic](Tropic)<br />
	* **box** : DynamicBehaviour\<WidthHeight\><br />
	* **maxDelta** : int<br />

* **TAttachHeightTrigger** -> [Tropic](Tropic)<br />
	* **t** : [Tropic](Tropic)<br />
	* **height** : DynamicBehaviour\<double\><br />
	* **trigger** : [Transform](Transform)\<bool\><br />

* **TThrottleMetrics** -> [Tropic](Tropic)<br />
	* **t** : [Tropic](Tropic)<br />
	* **maxDelta** : int<br />

* **TRectangle** -> [Tropic](Tropic)<br />
	A rectangle that expands to the given size<br />
	* **style** : \[ [TGraphicsStyle](TGraphicsStyle) \]<br />
	* **size** : [Tropic](Tropic)<br />

* **TCircle** -> [Tropic](Tropic)<br />
	* **radius** : double<br />
	* **style** : \[ [TGraphicsStyle](TGraphicsStyle) \]<br />

* **TGroup** -> [Tropic](Tropic)<br />
	* **c** : \[ [Tropic](Tropic) \]<br />

* **TCols** -> [Tropic](Tropic)<br />
	* **c** : \[ [Tropic](Tropic) \]<br />

* **TBaselineCols** -> [Tropic](Tropic)<br />
	* **c** : \[ [Tropic](Tropic) \]<br />

* **TBaselineLines** -> [Tropic](Tropic)<br />
	* **c** : \[ [Tropic](Tropic) \]<br />

* **TLines** -> [Tropic](Tropic)<br />
	* **c** : \[ [Tropic](Tropic) \]<br />

* **TGrid** -> [Tropic](Tropic)<br />
	* **c** : \[\[ [Tropic](Tropic) \]\]<br />

* **TColsDir** -> [Tropic](Tropic)<br />
	Arabic(RTL) versions. T*Dir are intended to use into Material. Generally, T*A versions are preferable.<br />
	* **t** : \[ [Tropic](Tropic) \]<br />
	* **isRTL** : bool<br />

* **TCols2Dir** -> [Tropic](Tropic)<br />
	* **t1** : [Tropic](Tropic)<br />
	* **t2** : [Tropic](Tropic)<br />
	* **isRTL** : bool<br />

* **TColsA** -> [Tropic](Tropic)<br />
	* **t** : \[ [Tropic](Tropic) \]<br />

* **TCols2A** -> [Tropic](Tropic)<br />
	* **t1** : [Tropic](Tropic)<br />
	* **t2** : [Tropic](Tropic)<br />

* **TBaselineColsDir** -> [Tropic](Tropic)<br />
	* **t** : \[ [Tropic](Tropic) \]<br />
	* **isRTL** : bool<br />

* **TBaselineCols2Dir** -> [Tropic](Tropic)<br />
	* **t1** : [Tropic](Tropic)<br />
	* **t2** : [Tropic](Tropic)<br />
	* **isRTL** : bool<br />

* **TBaselineColsA** -> [Tropic](Tropic)<br />
	* **t** : \[ [Tropic](Tropic) \]<br />

* **TBaselineCols2A** -> [Tropic](Tropic)<br />
	* **t1** : [Tropic](Tropic)<br />
	* **t2** : [Tropic](Tropic)<br />

* **TLinesDir** -> [Tropic](Tropic)<br />
	* **arr** : \[ [Tropic](Tropic) \]<br />
	* **isRTL** : bool<br />

* **TLines2Dir** -> [Tropic](Tropic)<br />
	* **t1** : [Tropic](Tropic)<br />
	* **t2** : [Tropic](Tropic)<br />
	* **isRTL** : bool<br />

* **TLinesA** -> [Tropic](Tropic)<br />
	* **arr** : \[ [Tropic](Tropic) \]<br />

* **TLines2A** -> [Tropic](Tropic)<br />
	* **t1** : [Tropic](Tropic)<br />
	* **t2** : [Tropic](Tropic)<br />

* **TBaselineLinesDir** -> [Tropic](Tropic)<br />
	* **arr** : \[ [Tropic](Tropic) \]<br />
	* **isRTL** : bool<br />

* **TBaselineLinesA** -> [Tropic](Tropic)<br />
	* **t** : \[ [Tropic](Tropic) \]<br />

* **TBaselineLines2A** -> [Tropic](Tropic)<br />
	* **t1** : [Tropic](Tropic)<br />
	* **t2** : [Tropic](Tropic)<br />

* **TBorderA** -> [Tropic](Tropic)<br />
	* **start** : double<br />
	* **top** : double<br />
	* **end** : double<br />
	* **bottom** : double<br />
	* **t** : [Tropic](Tropic)<br />

* **TBorderDir** -> [Tropic](Tropic)<br />
	* **start** : double<br />
	* **top** : double<br />
	* **end** : double<br />
	* **bottom** : double<br />
	* **t** : [Tropic](Tropic)<br />
	* **isRTL** : bool<br />

* **TPadA** -> [Tropic](Tropic)<br />
	* **x** : double<br />
	* **y** : double<br />
	* **t** : [Tropic](Tropic)<br />

* **TPadDir** -> [Tropic](Tropic)<br />
	* **x** : double<br />
	* **y** : double<br />
	* **t** : [Tropic](Tropic)<br />
	* **isRTL** : bool<br />

* **TGroupWithoutMetrics** -> [Tropic](Tropic)<br />
	TGroup with zero metrics<br />
	Useful inside complicated components with lots of layers, metrics of which aren't used<br />
	* **g** : \[ [Tropic](Tropic) \]<br />

* **TGroup2WithoutMetrics** -> [Tropic](Tropic)<br />
	* **g1** : [Tropic](Tropic)<br />
	* **g2** : [Tropic](Tropic)<br />

* **TGroupSameMetrics** -> [Tropic](Tropic)<br />
	* **g** : \[ [Tropic](Tropic) \]<br />

* **TGroup2SameMetrics** -> [Tropic](Tropic)<br />
	* **g1** : [Tropic](Tropic)<br />
	* **g2** : [Tropic](Tropic)<br />

* **TColsXCenter** -> [Tropic](Tropic)<br />
	* **cols** : \[ [Tropic](Tropic) \]<br />

* **TColsYCenter** -> [Tropic](Tropic)<br />
	* **cols** : \[ [Tropic](Tropic) \]<br />

* **TBaselineColsXCenter** -> [Tropic](Tropic)<br />
	* **cols** : \[ [Tropic](Tropic) \]<br />

* **TBaselineColsYCenter** -> [Tropic](Tropic)<br />
	* **cols** : \[ [Tropic](Tropic) \]<br />

* **TColsYCenterA** -> [Tropic](Tropic)<br />
	* **cols** : \[ [Tropic](Tropic) \]<br />

* **TLinesXCenter** -> [Tropic](Tropic)<br />
	* **lines** : \[ [Tropic](Tropic) \]<br />

* **TLinesYCenter** -> [Tropic](Tropic)<br />
	* **lines** : \[ [Tropic](Tropic) \]<br />

* **TBaselineLinesXCenter** -> [Tropic](Tropic)<br />
	* **lines** : \[ [Tropic](Tropic) \]<br />

* **TBaselineLinesYCenter** -> [Tropic](Tropic)<br />
	* **lines** : \[ [Tropic](Tropic) \]<br />

* **TColsSameWidth** -> [Tropic](Tropic)<br />
	Common helpers for creating groups of elements with the same available width or height<br />
	* **cols** : \[ [Tropic](Tropic) \]<br />

* **TColsSameHeight** -> [Tropic](Tropic)<br />
	* **cols** : \[ [Tropic](Tropic) \]<br />

* **TLinesSameWidth** -> [Tropic](Tropic)<br />
	* **lines** : \[ [Tropic](Tropic) \]<br />

* **TLinesSameHeight** -> [Tropic](Tropic)<br />
	* **lines** : \[ [Tropic](Tropic) \]<br />

* **TPad** -> [Tropic](Tropic)<br />
	Move the box x, y pixels, changing the size<br />
	* **x** : double<br />
	* **y** : double<br />
	* **t** : [Tropic](Tropic)<br />

* **TFrame** -> [Tropic](Tropic)<br />
	Add a rounded frame behind the given box<br />
	* **margin** : double<br />
	* **radius** : double<br />
	* **style** : \[ [TGraphicsStyle](TGraphicsStyle) \]<br />
	* **box** : [Tropic](Tropic)<br />

* **TFrameT** -> [Tropic](Tropic)<br />
	* **margin** : [Transform](Transform)\<double\><br />
	* **radius** : [Transform](Transform)\<double\><br />
	* **style** : [Transform](Transform)\<\[ [TGraphicsStyle](TGraphicsStyle) \]\><br />
	* **box** : [Tropic](Tropic)<br />

* **TFrameCustom** -> [Tropic](Tropic)<br />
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
	* **box** : [Tropic](Tropic)<br />

* **TRoundedFull** -> [Tropic](Tropic)<br />
	Round rectangle corners to maximum possible radius<br />
	* **style** : \[ [TGraphicsStyle](TGraphicsStyle) \]<br />
	* **size** : [Tropic](Tropic)<br />

* **TRounded4** -> [Tropic](Tropic)<br />
	* **radius** : double<br />
	* **style** : \[ [TGraphicsStyle](TGraphicsStyle) \]<br />
	* **size** : [Tropic](Tropic)<br />

* **TZoom** -> [Tropic](Tropic)<br />
	Resizes the form to fill the target metrics<br />
	* **content** : [Tropic](Tropic)<br />
	* **container** : [Tropic](Tropic)<br />
	* **keepAspect** : bool<br />

* **TZoomToFill** -> [Tropic](Tropic)<br />
	Resizes the form to fill the target metrics croping borders that don't fit, always keeps aspect ratio.<br />
	* **content** : [Tropic](Tropic)<br />
	* **container** : [Tropic](Tropic)<br />
	* **crop** : bool<br />

* **TZoomOnOverflow** -> [Tropic](Tropic)<br />
	* **content** : [Tropic](Tropic)<br />
	* **container** : [Tropic](Tropic)<br />
	* **keepAspect** : bool<br />

* **TCenterX** -> [Tropic](Tropic)<br />
	Horizontal centering<br />
	* **b** : [Tropic](Tropic)<br />

* **TCenterXIn** -> [Tropic](Tropic)<br />
	Horizontal centering inside the box<br />
	* **t** : [Tropic](Tropic)<br />
	* **box** : [Tropic](Tropic)<br />

* **TCenterY** -> [Tropic](Tropic)<br />
	Vertical centering<br />
	* **b** : [Tropic](Tropic)<br />

* **TCenterYIn** -> [Tropic](Tropic)<br />
	Vertical centering inside the box<br />
	* **t** : [Tropic](Tropic)<br />
	* **box** : [Tropic](Tropic)<br />

* **TCenter** -> [Tropic](Tropic)<br />
	Center in both directions<br />
	* **b** : [Tropic](Tropic)<br />

* **TCenterIn** -> [Tropic](Tropic)<br />
	Center inside the given box<br />
	* **b** : [Tropic](Tropic)<br />
	* **frame** : [Tropic](Tropic)<br />

* **TCenterInFixSize** -> [Tropic](Tropic)<br />
	* **b** : [Tropic](Tropic)<br />
	* **frame** : [Tropic](Tropic)<br />

* **TCenterScale** -> [Tropic](Tropic)<br />
	Center and scale with variable fill percentage, use 1.0/3.0 for centering<br />
	* **tropic** : [Tropic](Tropic)<br />
	* **xscale** : double<br />
	* **yscale** : double<br />

* **TFillXY** -> [Tropic](Tropic)<br />
	Grows in both direction<br />

* **TFillMax** -> [Tropic](Tropic)<br />
	Defines a filler which grows from 0,0 up to the maximum size, without preserving aspect ratio<br />
	* **maxWidth** : double<br />
	* **maxHeight** : double<br />

* **TFillMaxWY** -> [Tropic](Tropic)<br />
	* **maxWidth** : double<br />

* **TFillMaxHX** -> [Tropic](Tropic)<br />
	* **maxHeight** : double<br />

* **TFillMin** -> [Tropic](Tropic)<br />
	* **minWidth** : double<br />
	* **minHeight** : double<br />

* **TFillXH** -> [Tropic](Tropic)<br />
	Define a maximum expanding fill, and a given height/width<br />
	* **height** : double<br />

* **TFillXW** -> [Tropic](Tropic)<br />
	* **minWidth** : double<br />

* **TFillWY** -> [Tropic](Tropic)<br />
	* **width** : double<br />

* **TFillYH** -> [Tropic](Tropic)<br />
	* **minHeight** : double<br />

* **TFillXHT** -> [Tropic](Tropic)<br />
	* **height** : [Transform](Transform)\<double\><br />

* **TFillXWT** -> [Tropic](Tropic)<br />
	* **minWidth** : [Transform](Transform)\<double\><br />

* **TFillWYT** -> [Tropic](Tropic)<br />
	* **width** : [Transform](Transform)\<double\><br />

* **TFillYHT** -> [Tropic](Tropic)<br />
	* **minHeight** : [Transform](Transform)\<double\><br />

* **TFillXYXY** -> [Tropic](Tropic)<br />
	Define an expanding rectangle from minimum size to maximum size, without preserving aspect ratios in between.<br />
	* **minWidth** : double<br />
	* **minHeight** : double<br />
	* **maxWidth** : double<br />
	* **maxHeight** : double<br />

* **THeight** -> [Tropic](Tropic)<br />
	Crunch the tropic down to just the height. Notice if it has any interactivity, those are still active.<br />
	* **tropic** : [Tropic](Tropic)<br />

* **TWidth** -> [Tropic](Tropic)<br />
	Crunch the tropic flat to just the width. Notice if it has any interactivity, those are still active.<br />
	* **tropic** : [Tropic](Tropic)<br />

* **TFixSize** -> [Tropic](Tropic)<br />
	Override the size of this given tropic to the child<br />
	* **tropic** : [Tropic](Tropic)<br />
	* **size** : [Tropic](Tropic)<br />

* **TFormWH** -> [Tropic](Tropic)<br />
	Similar to TFormIn, but gets truthful wh available<br />
	* **form** : Form<br />
	* **wh** : WidthHeight<br />

* **TIfLazy** -> [Tropic](Tropic)<br />
	A lazy version of TIf. Notice that TIf allows significant optimizations, so normally, that is the<br />
	right choice.<br />
	* **value** : [Transform](Transform)\<bool\><br />
	* **f** : (bool) -> [Tropic](Tropic)<br />

* **TSelect** -> [Tropic](Tropic)<br />
	Normal interface to TSelect<br />
	* **value** : [Transform](Transform)\<?\><br />
	* **fn** : (?) -> [Tropic](Tropic)<br />

* **TSelect2** -> [Tropic](Tropic)<br />
	* **v1** : [Transform](Transform)\<?\><br />
	* **v2** : [Transform](Transform)\<??\><br />
	* **fn** : (?, ??) -> [Tropic](Tropic)<br />

* **TSelect3** -> [Tropic](Tropic)<br />
	* **v1** : [Transform](Transform)\<?\><br />
	* **v2** : [Transform](Transform)\<??\><br />
	* **v3** : [Transform](Transform)\<???\><br />
	* **fn** : (?, ??, ???) -> [Tropic](Tropic)<br />

* **TSelect4** -> [Tropic](Tropic)<br />
	* **v1** : [Transform](Transform)\<?\><br />
	* **v2** : [Transform](Transform)\<??\><br />
	* **v3** : [Transform](Transform)\<???\><br />
	* **v4** : [Transform](Transform)\<????\><br />
	* **fn** : (?, ??, ???, ????) -> [Tropic](Tropic)<br />

* **TMutableMaybe** -> [Tropic](Tropic)<br />
	* **v** : [Transform](Transform)\<Maybe\<[Tropic](Tropic)\>\><br />

* **TSelectMaybe** -> [Tropic](Tropic)<br />
	* **v** : [Transform](Transform)\<Maybe\<?\>\><br />
	* **fn** : (?) -> [Tropic](Tropic)<br />

* **TFSelect** -> [Tropic](Tropic)<br />
	TSelect supporting fusion, which can help with managing disposing<br />
	* **value** : [Transform](Transform)\<?\><br />
	* **fn** : [FFn](FFn)\<?, [Tropic](Tropic)\><br />

* **TLetMany** -> [Tropic](Tropic)<br />
	Shorthand to define a bunch of named tropics<br />
	* **items** : \[ Pair\<string, [Tropic](Tropic)\> \]<br />
	* **scope** : [Tropic](Tropic)<br />

* **TRotate90** -> [Tropic](Tropic)<br />
	Rotate 90 degrees, including the sizes<br />
	* **tropic** : [Tropic](Tropic)<br />

* **TRotate90Left** -> [Tropic](Tropic)<br />
	Rotate 90 degrees counter-clockwise, including the sizes<br />
	* **tropic** : [Tropic](Tropic)<br />

* **TShow** -> [Tropic](Tropic)<br />
	The tropic is actually destroyed/reconstructed when 'show' becomes false/true, in contrast<br />
	to TVisible. This is an exact alias to the common TIf(show, tropic, TEmpty) construct.<br />
	See TVisible for an optimized version that only hides the tropic.<br />
	* **show** : [Transform](Transform)\<bool\><br />
	* **tropic** : [Tropic](Tropic)<br />

* **TShowLazy** -> [Tropic](Tropic)<br />
	The tropic is destroyed/reconstructed when 'show' becomes false/true but tr fn called only once<br />
	and only when show becomes true<br />
	* **show** : [Transform](Transform)\<bool\><br />
	* **tr** : () -> [Tropic](Tropic)<br />

* **TVisibleLazy** -> [Tropic](Tropic)<br />
	Similar to TShowLazy<br />
	Constructs tr when show is true and just hides it when show is false<br />
	If show is false initially tr function isn't called until show is true<br />
	* **show** : [Transform](Transform)\<bool\><br />
	* **tr** : () -> [Tropic](Tropic)<br />

* **TCropSizeX** -> [Tropic](Tropic)<br />
	Crops only in X dimension<br />
	* **content** : [Tropic](Tropic)<br />
	* **width** : [Tropic](Tropic)<br />

* **TCropSizeY** -> [Tropic](Tropic)<br />
	Crops only in Y dimension<br />
	* **content** : [Tropic](Tropic)<br />
	* **height** : [Tropic](Tropic)<br />

* **TScrollable** -> [Tropic](Tropic)<br />
	---<br />
	TScrollable - DEPRECATED, use TScroll<br />
	---<br />
	If content is smaller than maxbox, the content size wins. The content gets the fill size from maxbox<br />
	[--Explain--] Could we remove this, as we already have tscroll.flow? Or probably just mark this as DEPRECATED or something like that<br />
	* **content** : [Tropic](Tropic)<br />
	* **maxbox** : [Tropic](Tropic)<br />
	* **style** : ScrollableStyle<br />
	* **state** : \[ [TScrollableState](TScrollableState) \]<br />

* **TScrollableWithBars** -> [Tropic](Tropic)<br />
	TScrollable with extra margins for scroll bars at the right and bottom<br />
	* **content** : [Tropic](Tropic)<br />
	* **maxbox** : [Tropic](Tropic)<br />
	* **style** : ScrollableStyle<br />
	* **state** : \[ [TScrollableState](TScrollableState) \]<br />

* **TScrollableEdged** -> [Tropic](Tropic)<br />
	Another approach to make scrollable with bars, but now the space for the scrollbars isn't reserved all the time:<br />
	they appear only when needed. Also, scrollbars drawn by this function are always visible on the screen<br />
	* **content** : [Tropic](Tropic)<br />
	* **maxbox** : [Tropic](Tropic)<br />
	* **style** : ScrollableStyle<br />
	* **state** : \[ [TScrollableState](TScrollableState) \]<br />
	* **background** : Maybe\<([Tropic](Tropic)) -> [Tropic](Tropic)\><br />
	* **foreground** : Maybe\<([Tropic](Tropic)) -> [Tropic](Tropic)\><br />

* **TAcc2Size** -> [Tropic](Tropic)<br />
	Converts TAcc to Tropic with empty form and same size<br />
	Doesn't dispose TAcc disposers<br />
	* **acc** : TAcc<br />

* **TCopySize** -> [Tropic](Tropic)<br />
	Copies size of content to copyFn, copyFn result has no effect on overall metrics<br />
	If above is true result of copyFn is placed on top of content<br />
	Useful when you need to place TInteractive above or below another one<br />
	* **content** : [Tropic](Tropic)<br />
	* **copyFn** : (**size** : [Tropic](Tropic)) -> [Tropic](Tropic)<br />
	* **above** : bool<br />

* **TCopySize2** -> [Tropic](Tropic)<br />
	Similar to TCopySize, only resulting tropic has metrics of copyFn<br />
	copyFn has two parameters: size of the content, and content itself<br />
	* **content** : [Tropic](Tropic)<br />
	* **copyFn** : (**size** : [Tropic](Tropic), **content** : [Tropic](Tropic)) -> [Tropic](Tropic)<br />

* **TBaseline** -> [Tropic](Tropic)<br />
	Set tropic baseline from top of it<br />
	* **baseline** : [Transform](Transform)\<double\><br />
	* **content** : [Tropic](Tropic)<br />

* **TLongTouch** -> [Tropic](Tropic)<br />
	Handling long tapping<br />
	* **duration** : int<br />
	* **fn** : () -> void<br />
	* **handle** : bool<br />
	* **tropic** : [Tropic](Tropic)<br />

* **TransformTAcc2** -> [Tropic](Tropic)<br />
	Simplified version of TransformTAcc<br />
	* **fn** : (([Tropic](Tropic)) -> TAcc) -> TAcc<br />

* **TProportionGrid** -> [Tropic](Tropic)<br />
	without Fill doesn't work in flash<br />
	with Fill doesn't work on  Windows Phone (text input loses focus on touch up)<br />
	* **c** : \[\[ Pair\<[Transform](Transform)\<Factor\>, [Tropic](Tropic)\> \]\]<br />

* **TProportionLines** -> [Tropic](Tropic)<br />
	* **c** : \[ Pair\<[Transform](Transform)\<double\>, [Tropic](Tropic)\> \]<br />

* **TProportionCols** -> [Tropic](Tropic)<br />
	* **c** : \[ Pair\<[Transform](Transform)\<double\>, [Tropic](Tropic)\> \]<br />

* **TProportionBaselineCols** -> [Tropic](Tropic)<br />
	* **c** : \[ Pair\<[Transform](Transform)\<double\>, [Tropic](Tropic)\> \]<br />

* **TProportionColsA** -> [Tropic](Tropic)<br />
	* **c** : \[ Pair\<[Transform](Transform)\<double\>, [Tropic](Tropic)\> \]<br />
	* **isRTL** : bool<br />

* **TAvailableWidth** -> [Tropic](Tropic)<br />
	Helpers to set available for only width or only height<br />
	* **tr** : [Tropic](Tropic)<br />
	* **available** : [Transform](Transform)\<double\><br />

* **TAvailableHeight** -> [Tropic](Tropic)<br />
	* **tr** : [Tropic](Tropic)<br />
	* **available** : [Transform](Transform)\<double\><br />

* **TAvailableWidthHeight** -> [Tropic](Tropic)<br />
	* **tr** : [Tropic](Tropic)<br />
	* **availableW** : [Transform](Transform)\<double\><br />
	* **availableH** : [Transform](Transform)\<double\><br />

* **TCropWidth** -> [Tropic](Tropic)<br />
	* **tr** : [Tropic](Tropic)<br />
	* **w** : [Transform](Transform)\<double\><br />

* **TCropHeight** -> [Tropic](Tropic)<br />
	* **tr** : [Tropic](Tropic)<br />
	* **h** : [Transform](Transform)\<double\><br />

* **TAlignStart** -> [Tropic](Tropic)<br />
	* **t** : [Tropic](Tropic)<br />

* **TAlignStartDir** -> [Tropic](Tropic)<br />
	Align left if LTR, align right if RTL<br />
	* **t** : [Tropic](Tropic)<br />
	* **isRTL** : bool<br />

* **TAlignEnd** -> [Tropic](Tropic)<br />
	* **t** : [Tropic](Tropic)<br />

* **TAlignEndDir** -> [Tropic](Tropic)<br />
	Align right if LTR, align left if RTL<br />
	* **t** : [Tropic](Tropic)<br />
	* **isRTL** : bool<br />

* **TAlignLeft** -> [Tropic](Tropic)<br />
	* **t** : [Tropic](Tropic)<br />

* **TAlignTop** -> [Tropic](Tropic)<br />
	* **t** : [Tropic](Tropic)<br />

* **TAlignRight** -> [Tropic](Tropic)<br />
	* **t** : [Tropic](Tropic)<br />

* **TAlignBottom** -> [Tropic](Tropic)<br />
	* **t** : [Tropic](Tropic)<br />

* **TAlignTopLeft** -> [Tropic](Tropic)<br />
	* **t** : [Tropic](Tropic)<br />

* **TAlignTopCenter** -> [Tropic](Tropic)<br />
	* **t** : [Tropic](Tropic)<br />

* **TAlignTopRight** -> [Tropic](Tropic)<br />
	* **t** : [Tropic](Tropic)<br />

* **TAlignCenterRight** -> [Tropic](Tropic)<br />
	* **t** : [Tropic](Tropic)<br />

* **TAlignBottomRight** -> [Tropic](Tropic)<br />
	* **t** : [Tropic](Tropic)<br />

* **TAlignBottomCenter** -> [Tropic](Tropic)<br />
	* **t** : [Tropic](Tropic)<br />

* **TAlignBottomLeft** -> [Tropic](Tropic)<br />
	* **t** : [Tropic](Tropic)<br />

* **TAlignCenterLeft** -> [Tropic](Tropic)<br />
	* **t** : [Tropic](Tropic)<br />

* **TBorderT** -> [Tropic](Tropic)<br />
	Dynamic version of TBorder<br />
	* **left** : [Transform](Transform)\<double\><br />
	* **top** : [Transform](Transform)\<double\><br />
	* **right** : [Transform](Transform)\<double\><br />
	* **bottom** : [Transform](Transform)\<double\><br />
	* **t** : [Tropic](Tropic)<br />

* **TDecorator** -> [Tropic](Tropic)<br />
	* **tr** : [Tropic](Tropic)<br />
	* **decorators** : \[ Pair\<[Transform](Transform)\<bool\>, ([Transform](Transform)\<WidthHeight\>) -> [Tropic](Tropic)\> \]<br />
	* **above** : bool<br />

* **TDynamicText** -> [Tropic](Tropic)<br />
	Helper for dynamic text<br />
	* **text** : [Transform](Transform)\<string\><br />
	* **style** : \[ [TParagraphStyle](TParagraphStyle) \]<br />

* **THTMLText** -> [Tropic](Tropic)<br />
	* **text** : string<br />
	* **style** : \[ [TCharacterStyle](TCharacterStyle) \]<br />

* **THTMLDynamicText** -> [Tropic](Tropic)<br />
	* **text** : [Transform](Transform)\<string\><br />
	* **style** : \[ [TParagraphStyle](TParagraphStyle) \]<br />

* **TDebugMetrics** -> [Tropic](Tropic)<br />
	TDebug that shows metrics on top of the tropic<br />
	* **c** : int<br />
	* **tr** : [Tropic](Tropic)<br />

* **TDebugPositionScale** -> [Tropic](Tropic)<br />
	* **c** : int<br />
	* **tr** : [Tropic](Tropic)<br />

* **TDebugRed** -> [Tropic](Tropic)<br />
	* **t** : [Tropic](Tropic)<br />

* **TDebugGreen** -> [Tropic](Tropic)<br />
	* **t** : [Tropic](Tropic)<br />

* **TDebugBlue** -> [Tropic](Tropic)<br />
	* **t** : [Tropic](Tropic)<br />

* **TDebugPurple** -> [Tropic](Tropic)<br />
	* **t** : [Tropic](Tropic)<br />

* **TDebugMetricsRed** -> [Tropic](Tropic)<br />
	* **t** : [Tropic](Tropic)<br />

* **TDebugMetricsGreen** -> [Tropic](Tropic)<br />
	* **t** : [Tropic](Tropic)<br />

* **TDebugMetricsBlue** -> [Tropic](Tropic)<br />
	* **t** : [Tropic](Tropic)<br />

* **TDebugMetricsPurple** -> [Tropic](Tropic)<br />
	* **t** : [Tropic](Tropic)<br />

* **TDebugConstruct** -> [Tropic](Tropic)<br />
	* **tag** : string<br />
	* **tr** : [Tropic](Tropic)<br />

* **TDebugInteractive** -> [Tropic](Tropic)<br />
	* **tr** : [Tropic](Tropic)<br />

* **TEvenGrid** -> [Tropic](Tropic)<br />
	* **content** : \[\[ [Tropic](Tropic) \]\]<br />

* **TConstructRenderable** -> [Tropic](Tropic)<br />
	* **constructors** : \[ () -> () -> void \]<br />
	* **content** : [Tropic](Tropic)<br />

* **wh2Tropic** -> [Tropic](Tropic)<br />
	* **wh** : WidthHeight<br />

* **TZoomMax** -> [Tropic](Tropic)<br />
	Zoom tropic if its metrics are bigger than maxWH<br />
	* **tr** : [Tropic](Tropic)<br />
	* **maxWH** : [Transform](Transform)\<WidthHeight\><br />

* **TZoomMaxWidth** -> [Tropic](Tropic)<br />
	Zoom tropic if its width is bigger than maxWidth<br />
	* **tr** : [Tropic](Tropic)<br />
	* **maxWidth** : [Transform](Transform)\<double\><br />

* **TZoomMaxHeight** -> [Tropic](Tropic)<br />
	Zoom tropic if its height is bigger than maxHeight<br />
	* **tr** : [Tropic](Tropic)<br />
	* **maxHeight** : [Transform](Transform)\<double\><br />

* **disableMouseWheelBelow** -> [Tropic](Tropic)<br />
	Helpers to make Tropic not transparent for events<br />
	* **content** : [Tropic](Tropic)<br />

* **disableInteractivesBelow** -> [Tropic](Tropic)<br />
	* **content** : [Tropic](Tropic)<br />

* **blockInteractives** -> [Tropic](Tropic)<br />
	Helper to create event blocker layer above element<br />
	* **content** : [Tropic](Tropic)<br />

* **TCheckeredRectangle** -> [Tropic](Tropic)<br />
	Helpers to make checkered graphics<br />
	* **style1** : \[ [TGraphicsStyle](TGraphicsStyle) \]<br />
	* **style2** : \[ [TGraphicsStyle](TGraphicsStyle) \]<br />
	* **content** : [Tropic](Tropic)<br />

* **TCheckeredRounded** -> [Tropic](Tropic)<br />
	* **nw** : double<br />
	* **ne** : double<br />
	* **lw** : double<br />
	* **le** : double<br />
	* **style1** : \[ [TGraphicsStyle](TGraphicsStyle) \]<br />
	* **style2** : \[ [TGraphicsStyle](TGraphicsStyle) \]<br />
	* **content** : [Tropic](Tropic)<br />

* **TMouseWheelInteractive** -> [Tropic](Tropic)<br />
	* **manager** : TManager<br />
	* **content** : [Tropic](Tropic)<br />
	* **deltaX** : (double) -> bool<br />
	* **deltaY** : (double) -> bool<br />

* **T3DStage** -> [Tropic](Tropic)<br />
	* **scene** : [F3DObject](F3DObject)<br />
	* **camera** : [F3DObject](F3DObject)<br />
	* **size** : [Tropic](Tropic)<br />
	* **style** : \[ [F3DStageStyle](F3DStageStyle) \]<br />

* **THTMLStage** -> [Tropic](Tropic)<br />
	* **wh** : [Transform](Transform)\<WidthHeight\><br />
	* **constructor** : (**stage** : native) -> () -> void<br />

* **TMoveClip** -> [Tropic](Tropic)<br />
	Helper to move already rendered clip from one spot to another<br />
	Automatically dettaches and reattaches to original clip if tropic passed to 'fn' is rendered anywhere<br />
	* **t** : [Tropic](Tropic)<br />
	* **fn** : ([Tropic](Tropic)) -> void<br />

* **TCanvas** -> [Tropic](Tropic)<br />
	Draws content with 'canvas' renderer<br />
	Works only in js with 'html' renderer, for other targets identical to regular clip<br />
	WARNING: Doesn't support native widgets making it applicable only to groups of graphical objects<br />
	* **content** : [Tropic](Tropic)<br />

* **TShowKeepMetrics** -> [Tropic](Tropic)<br />
	TShow that doesn't shrink in size after content is hidden<br />
	Has empty size initially if content is hidden<br />
	* **show** : [Transform](Transform)\<bool\><br />
	* **content** : [Tropic](Tropic)<br />

* **TIfFits** -> [Tropic](Tropic)<br />
	Shows fullSizeContent only if available space is greater than minimum size required to show it,<br />
	Otherwise shows reducedSizeContent<br />
	* **fullSizeContent** : [Tropic](Tropic)<br />
	* **reducedSizeContent** : [Tropic](Tropic)<br />

* **TIfFitsWidth** -> [Tropic](Tropic)<br />
	* **fullSizeContent** : [Tropic](Tropic)<br />
	* **reducedSizeContent** : [Tropic](Tropic)<br />

* **TIfFitsHeight** -> [Tropic](Tropic)<br />
	* **fullSizeContent** : [Tropic](Tropic)<br />
	* **reducedSizeContent** : [Tropic](Tropic)<br />

* **TShowIfFits** -> [Tropic](Tropic)<br />
	Shows content only if available space is greater than minimum size required to show it<br />
	* **content** : [Tropic](Tropic)<br />

* **TShowIfFitsWidth** -> [Tropic](Tropic)<br />
	* **content** : [Tropic](Tropic)<br />

* **TShowIfFitsHeight** -> [Tropic](Tropic)<br />
	* **content** : [Tropic](Tropic)<br />

* **TRenderable** -> [Tropic](Tropic)<br />
	Detect is tropic inside viewbox<br />
	* **renderable** : DynamicBehaviour\<bool\><br />
	* **t** : [Tropic](Tropic)<br />

* **TScroll** -> [Tropic](Tropic)<br />
	* **manager** : TManager<br />
	* **content** : [Tropic](Tropic)<br />
	* **box** : [Tropic](Tropic)<br />
	* **style** : \[ [TScrollStyle](TScrollStyle) \]<br />

