## Flow Wiki<br />

### **FForm**<br />

* **[FText](FText)**<br />
	* **text** : [Transform](Transform)\<string\><br />
	* **style** : \[ [FTextStyle](FTextStyle) \]<br />

* **[FParagraph](FParagraph)**<br />
	* **text** : [Transform](Transform)\<string\><br />
	* **style** : \[ [FParagraphStyle](FParagraphStyle) \]<br />

* **[FGraphics](FGraphics)**<br />
	* **path** : [Transform](Transform)\<\[ StaticGraphicOp \]\><br />
	* **style** : [Transform](Transform)\<\[ GraphicsStyle \]\><br />

* **[FTranslate](FTranslate)**<br />
	* **x** : [Transform](Transform)\<double\><br />
	* **y** : [Transform](Transform)\<double\><br />
	* **form** : [FForm](FForm)<br />

* **[FScale](FScale)**<br />
	* **x** : [Transform](Transform)\<double\><br />
	* **y** : [Transform](Transform)\<double\><br />
	* **form** : [FForm](FForm)<br />

* **[FRotate](FRotate)**<br />
	* **degree** : [Transform](Transform)\<double\><br />
	* **form** : [FForm](FForm)<br />

* **[FAlpha](FAlpha)**<br />
	* **alpha** : [Transform](Transform)\<double\><br />
	* **form** : [FForm](FForm)<br />

* **[FVisible](FVisible)**<br />
	* **visible** : [Transform](Transform)\<bool\><br />
	* **form** : [FForm](FForm)<br />

* **[FRenderable](FRenderable)**<br />
	Tells if clip is inside visible view bounds<br />
	* **renderable** : DynamicBehaviour\<bool\><br />
	* **form** : [FForm](FForm)<br />

* **[FGroup](FGroup)**<br />
	* **layers** : \[ [FForm](FForm) \]<br />
	* **zorder** : bool<br />

* **[FGroup2](FGroup2)**<br />
	* **layer1** : [FForm](FForm)<br />
	* **layer2** : [FForm](FForm)<br />
	* **zorder** : bool<br />

* **[FEmpty](FEmpty)**<br />

* **[FBorder](FBorder)**<br />
	* **left** : double<br />
	* **top** : double<br />
	* **right** : double<br />
	* **bottom** : double<br />
	* **form** : [FForm](FForm)<br />

* **[FMask2](FMask2)**<br />
	* **main** : [FForm](FForm)<br />
	* **mask** : [FForm](FForm)<br />
	* **stack** : native<br />

* **[FInteractive](FInteractive)**<br />
	* **listeners** : \[ EventHandler \]<br />
	* **form** : [FForm](FForm)<br />

* **[FFilter2](FFilter2)**<br />
	* **filters** : \[ Filters \]<br />
	* **form** : [FForm](FForm)<br />
	* **stack** : native<br />

* **[FCursor](FCursor)**<br />
	* **shape** : CursorShape2<br />
	* **form** : [FForm](FForm)<br />

* **[FInspect](FInspect)**<br />
	ITransformMatrix only work<br />
	Other inspectors here only for backward compatability with Forms<br />
	* **inspectors** : \[ [FInspector](FInspector) \]<br />
	* **form** : [FForm](FForm)<br />

* **[FMutable2](FMutable2)**<br />
	* **form** : [Transform](Transform)\<[FForm](FForm)\><br />
	* **stack** : native<br />

* **[FDecorator2](FDecorator2)**<br />
	* **form** : [FForm](FForm)<br />
	* **decorators** : \[ Pair\<[Transform](Transform)\<bool\>, () -> [FForm](FForm)\> \]<br />
	* **above** : bool<br />
	* **stack** : native<br />

* **[FCrop2](FCrop2)**<br />
	* **left** : [Transform](Transform)\<double\><br />
	* **top** : [Transform](Transform)\<double\><br />
	* **width** : [Transform](Transform)\<double\><br />
	* **height** : [Transform](Transform)\<double\><br />
	* **form** : [FForm](FForm)<br />
	* **stack** : native<br />

* **[FControlFocus](FControlFocus)**<br />
	* **focus** : DynamicBehaviour\<bool\><br />
	* **form** : [FForm](FForm)<br />

* **[FPicture](FPicture)**<br />
	* **url** : string<br />
	* **size** : DynamicBehaviour\<WidthHeight\><br />
	* **style** : \[ PictureStyle \]<br />

* **[FConstructor](FConstructor)**<br />
	* **form** : [FForm](FForm)<br />
	* **fn** : () -> () -> void<br />

* **[FCreate2](FCreate2)**<br />
	* **current** : ref [FForm](FForm)<br />
	* **fn** : () -> [FForm](FForm)<br />

* **[FFullWindow](FFullWindow)**<br />
	* **fullscreen** : DynamicBehaviour\<bool\><br />
	* **available** : DynamicBehaviour\<WidthHeight\><br />
	* **form** : [FForm](FForm)<br />

* **[FFullScreen](FFullScreen)**<br />
	* **fullscreen** : DynamicBehaviour\<bool\><br />
	* **available** : DynamicBehaviour\<WidthHeight\><br />
	* **form** : [FForm](FForm)<br />

* **[FMForm](FMForm)**<br />
	* **form** : Form<br />

* **[FBaseline](FBaseline)**<br />
	* **baseline** : [Behaviour](Behaviour)\<double\><br />
	* **form** : [FForm](FForm)<br />

* **[FSize2](FSize2)**<br />
	* **widthHeight** : [Behaviour](Behaviour)\<WidthHeight\><br />
	* **form** : [FForm](FForm)<br />

* **[FAvailable2](FAvailable2)**<br />
	* **widthHeight** : [Behaviour](Behaviour)\<WidthHeight\><br />
	* **form** : [FForm](FForm)<br />

* **[FAccess](FAccess)**<br />
	* **properties** : \[ [FAccessProperty](FAccessProperty) \]<br />
	* **form** : [FForm](FForm)<br />

* **[FRealHTML](FRealHTML)**<br />
	* **url** : string<br />
	* **wh** : [Transform](Transform)\<WidthHeight\><br />
	* **style** : \[ RealHTMLStyle \]<br />

* **[FSetPending](FSetPending)**<br />
	* **pending** : [Transform](Transform)\<int\><br />
	* **form** : [FForm](FForm)<br />

* **[FVideo](FVideo)**<br />
	If widthheihgt is 0,0 size is automatic, otherwise defined<br />
	* **url** : string<br />
	* **wh** : DynamicBehaviour\<WidthHeight\><br />
	* **style** : \[ [FVideoStyle](FVideoStyle) \]<br />

* **[FTextInput](FTextInput)**<br />
	* **content** : DynamicBehaviour\<string\><br />
	* **wh** : DynamicBehaviour\<WidthHeight\><br />
	* **style** : \[ [FTextInputStyle](FTextInputStyle) \]<br />

* **[FDynamicGroup2](FDynamicGroup2)**<br />
	* **stackChanges** : DynamicBehaviour\<\[ [FGroupChange](FGroupChange) \]\><br />
	* **currentStack** : DynamicBehaviour\<\[ [FForm](FForm) \]\><br />
	* **stack** : native<br />

* **[FNativeForm](FNativeForm)**<br />
	* **init** : flow<br />
	* **metrics** : [Behaviour](Behaviour)\<FormMetrics\><br />
	* **fform** : () -> [FForm](FForm)<br />
	* **fn** : (**available** : [Behaviour](Behaviour)\<WidthHeight\>, **zorder** : \[ int \], **tabOrder** : \[ int \]) -> NativeRenderResult<br />

* **[FCanvas](FCanvas)**<br />
	Draws content with 'canvas' renderer<br />
	Works only in js with 'html' renderer, for other targets identical to regular clip<br />
	WARNING: Doesn't support native widgets making it applicable only to groups of graphical objects<br />
	* **content** : [FForm](FForm)<br />

* **F3DStage** -> [FForm](FForm)<br />
	* **wh** : [Transform](Transform)\<WidthHeight\><br />
	* **scene** : [F3DObject](F3DObject)<br />
	* **camera** : [F3DObject](F3DObject)<br />
	* **style** : \[ [F3DStageStyle](F3DStageStyle) \]<br />

