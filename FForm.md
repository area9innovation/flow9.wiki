## Flow Wiki<br />

### **FForm**<br />


* **FText**<br />

	* **text** - [Transform](Transform)\<string\> <br />
	* **style** - \[CharacterStyle\] <br />


* **FParagraph**<br />

	* **text** - [Transform](Transform)\<string\> <br />
	* **style** - \[[FParagraphStyle](FParagraphStyle)\] <br />


* **FGraphics**<br />

	* **path** - \[StaticGraphicOp\] <br />
	* **style** - \[GraphicsStyle\] <br />


* **FTranslate**<br />

	* **x** - [Transform](Transform)\<double\> <br />
	* **y** - [Transform](Transform)\<double\> <br />
	* **form** - [FForm](FForm) <br />


* **FScale**<br />

	* **x** - [Transform](Transform)\<double\> <br />
	* **y** - [Transform](Transform)\<double\> <br />
	* **form** - [FForm](FForm) <br />


* **FRotate**<br />

	* **degree** - [Transform](Transform)\<double\> <br />
	* **form** - [FForm](FForm) <br />


* **FAlpha**<br />

	* **alpha** - [Transform](Transform)\<double\> <br />
	* **form** - [FForm](FForm) <br />


* **FVisible**<br />

	* **visible** - [Transform](Transform)\<bool\> <br />
	* **form** - [FForm](FForm) <br />


* **FRenderable**<br />

	* **renderable** - [Transform](Transform)\<bool\> <br />
	* **form** - [FForm](FForm) <br />


* **FGroup**<br />

	* **layers** - \[[FForm](FForm)\] <br />
	* **zorder** - bool <br />


* **FGroup2**<br />

	* **layer1** - [FForm](FForm) <br />
	* **layer2** - [FForm](FForm) <br />
	* **zorder** - bool <br />


* **FEmpty**<br />



* **FBorder**<br />

	* **left** - double <br />
	* **top** - double <br />
	* **right** - double <br />
	* **bottom** - double <br />
	* **form** - [FForm](FForm) <br />


* **FMask2**<br />

	* **main** - [FForm](FForm) <br />
	* **mask** - [FForm](FForm) <br />
	* **stack** - native <br />


* **FInteractive**<br />

	* **listeners** - \[EventHandler\] <br />
	* **form** - [FForm](FForm) <br />


* **FFilter2**<br />

	* **filters** - \[Filters\] <br />
	* **form** - [FForm](FForm) <br />
	* **stack** - native <br />


* **FCursor**<br />

	* **shape** - CursorShape2 <br />
	* **form** - [FForm](FForm) <br />


* **FInspect**<br />
	ITransformMatrix only work<br />
	Other inspectors here only for backward compatability with Forms<br />

	* **inspectors** - \[[FInspector](FInspector)\] <br />
	* **form** - [FForm](FForm) <br />


* **FMutable2**<br />

	* **form** - [Transform](Transform)\<[FForm](FForm)\> <br />
	* **stack** - native <br />


* **FDecorator2**<br />

	* **form** - [FForm](FForm) <br />
	* **decorators** - \[Pair\<[Transform](Transform)\<bool\>, () -> [FForm](FForm)\>\] <br />
	* **above** - bool <br />
	* **stack** - native <br />


* **FCrop2**<br />

	* **left** - [Transform](Transform)\<double\> <br />
	* **top** - [Transform](Transform)\<double\> <br />
	* **width** - [Transform](Transform)\<double\> <br />
	* **height** - [Transform](Transform)\<double\> <br />
	* **form** - [FForm](FForm) <br />
	* **stack** - native <br />


* **FControlFocus**<br />

	* **focus** - DynamicBehaviour\<bool\> <br />
	* **form** - [FForm](FForm) <br />


* **FPicture**<br />

	* **url** - string <br />
	* **size** - DynamicBehaviour\<WidthHeight\> <br />
	* **style** - \[PictureStyle\] <br />


* **FConstructor**<br />

	* **form** - [FForm](FForm) <br />
	* **fn** - () -> () -> void <br />


* **FCreate2**<br />

	* **current** - ref [FForm](FForm) <br />
	* **fn** - () -> [FForm](FForm) <br />


* **FFullWindow**<br />

	* **fullscreen** - DynamicBehaviour\<bool\> <br />
	* **available** - DynamicBehaviour\<WidthHeight\> <br />
	* **form** - [FForm](FForm) <br />


* **FMForm**<br />

	* **form** - Form <br />


* **FBaseline**<br />

	* **baseline** - [Behaviour](Behaviour)\<double\> <br />
	* **form** - [FForm](FForm) <br />


* **FSize2**<br />

	* **widthHeight** - [Behaviour](Behaviour)\<WidthHeight\> <br />
	* **form** - [FForm](FForm) <br />


* **FAvailable2**<br />

	* **widthHeight** - [Behaviour](Behaviour)\<WidthHeight\> <br />
	* **form** - [FForm](FForm) <br />


* **FAccess**<br />

	* **properties** - \[[FAccessProperty](FAccessProperty)\] <br />
	* **form** - [FForm](FForm) <br />


* **FRealHTML**<br />

	* **url** - string <br />
	* **wh** - [Transform](Transform)\<WidthHeight\> <br />
	* **style** - \[RealHTMLStyle\] <br />


* **FSetPending**<br />

	* **pending** - [Transform](Transform)\<int\> <br />
	* **form** - [FForm](FForm) <br />


* **FVideo**<br />
	If widthheihgt is 0,0 size is automatic, otherwise defined<br />

	* **url** - string <br />
	* **wh** - DynamicBehaviour\<WidthHeight\> <br />
	* **style** - \[[FVideoStyle](FVideoStyle)\] <br />


* **FTextInput**<br />

	* **content** - DynamicBehaviour\<string\> <br />
	* **wh** - DynamicBehaviour\<WidthHeight\> <br />
	* **style** - \[[FTextInputStyle](FTextInputStyle)\] <br />


* **FDynamicGroup2**<br />

	* **stackChanges** - DynamicBehaviour\<\[[FGroupChange](FGroupChange)\]\> <br />
	* **currentStack** - DynamicBehaviour\<\[[FForm](FForm)\]\> <br />
	* **stack** - native <br />


* **FNativeForm**<br />

	* **init** - flow <br />
	* **metrics** - [Behaviour](Behaviour)\<FormMetrics\> <br />
	* **fform** - () -> [FForm](FForm) <br />
	* **fn** - (**available** - [Behaviour](Behaviour)\<WidthHeight\>, **zorder** - \[int\], **tabOrder** - \[int\]) -> NativeRenderResult <br />


