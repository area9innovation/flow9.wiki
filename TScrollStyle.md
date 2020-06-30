## Flow Wiki<br />

### **TScrollStyle**<br />

* **TScrollSetPosition**<br />
	Provides ability to move to a specific place. (Does not reflect where it is placed)<br />
	* **position** : [Transform](Transform)\<Point\><br />

* **TScrollBound**<br />
	* **x** : [Transform](Transform)\<bool\><br />
	* **y** : [Transform](Transform)\<bool\><br />

* **TScrollInspectVisible**<br />
	Provide insight into what is currently visible.<br />
	* **topleft** : DynamicBehaviour\<Point\><br />
	* **widthHeight** : DynamicBehaviour\<WidthHeight\><br />

* **TScrollEnabled**<br />
	* **enabled** : [Transform](Transform)\<bool\><br />

* **TScrollDontHandle**<br />
	Do not handle the mouse events, so they are also sent to stuff below<br />

* **TScrollPersistent**<br />
	If false - hides scrollbars if no scroll is happening<br />
	true by default<br />
	* **persistent** : [Transform](Transform)\<bool\><br />

* **TScrollDisableMouseWheel**<br />
	Disables Mouse Wheel<br />

* **TReverseMouseWheel**<br />

* **TScrollDisableOutOfBounds**<br />
	* **disable** : [Transform](Transform)\<bool\><br />

* **TScrollKeysEnabled**<br />
	* **enabled** : [Transform](Transform)\<bool\><br />

* **TScrollbarsVisible**<br />
	* **x** : DynamicBehaviour\<bool\><br />
	* **y** : DynamicBehaviour\<bool\><br />

* **TScrollbars**<br />
	* **x** : TScrollbarStyle<br />
	* **y** : TScrollbarStyle<br />

* **TExpandOnHover**<br />
	* **expand** : bool<br />

* **TScrollBarTop**<br />

* **TScrollBarStart**<br />

* **TScrollCropByContent**<br />

* **TScrollOutOfBounds**<br />
	* **x** : DynamicBehaviour\<double\><br />
	* **y** : DynamicBehaviour\<double\><br />

* **TScrollWidthHeight**<br />
	* **content** : DynamicBehaviour\<WidthHeight\><br />
	* **box** : DynamicBehaviour\<WidthHeight\><br />

* **TEnabled**<br />
	* **enabled** : [Transform](Transform)\<bool\><br />

* **TOnScrolledToBottom**<br />
	* **event** : () -> void<br />

* **TOnScrolledToSide**<br />
	* **event** : () -> void<br />

* **TKeyFilter**<br />
	* **fn** : (**key** : KeyEvent) -> bool<br />

* **TScrollFadeContent**<br />
	* **color** : int<br />
	* **width** : double<br />

* **TScrollMouseEnabled**<br />
	* **enabled** : [Transform](Transform)\<bool\><br />

* **TScrollPosition**<br />
	* **position** : DynamicBehaviour\<Point\><br />

* **TCurrentInteractive**<br />
	* **current** : DynamicBehaviour\<Maybe\<bool\>\><br />

* **TMouseXY**<br />
	Where is the mouse in local x,y coordinates?<br />
	* **point** : DynamicBehaviour\<Point\><br />

* **TScrollMoving**<br />
	* **moving** : DynamicBehaviour\<bool\><br />

* **TScrollXMoving**<br />
	* **moving** : DynamicBehaviour\<bool\><br />

* **TScrollYMoving**<br />
	* **moving** : DynamicBehaviour\<bool\><br />

* **TScrollInspectShowScrolling**<br />
	* **show** : DynamicBehaviour\<bool\><br />

* **TSetRTL**<br />
	* **rtl** : bool<br />

* **TScrollPercent**<br />
	* **percent** : DynamicBehaviour\<Point\><br />

* **TScrollbarsAdditionalBox**<br />
	* **box** : [Transform](Transform)\<WidthHeight\><br />

* **TScrollbarOverlapContent**<br />
	* **overlap** : bool<br />

* **TScrollAxisEnabled**<br />
	* **x** : [Transform](Transform)\<bool\><br />
	* **y** : [Transform](Transform)\<bool\><br />

