## Flow Wiki<br />

### **MouseOnDownAroundState**<br />

* **MOnClick**<br />
	Only one type of MOnClick* is called when several conflicting styles are used.<br />
	For example if button has MOnClick and MOnTripleClick, only MOnTripleClick on triple click.<br />
	If click starts some async task, then consider to use MOnClickAsync instead<br />
	* **click** : () -> void<br />

* **MOnMiddleClick**<br />
	* **click** : () -> void<br />

* **MOnRightClick**<br />
	* **click** : () -> void<br />

* **MMousePosition**<br />
	Mouse coordinates inside component<br />
	* **point** : DynamicBehaviour\<Point\><br />

* **MOnDoubleClick**<br />
	* **click** : () -> void<br />

* **MOnTripleClick**<br />
	* **click** : () -> void<br />

* **MOnClickAsync**<br />
	Blocks button till the end of async action started by the click<br />
	* **click** : (() -> void) -> void<br />

* **MOnLongClick**<br />
	* **click** : () -> void<br />

* **MOnLongTouch**<br />
	* **touch** : () -> void<br />

* **MLongTouchDelay**<br />
	* **delay** : int<br />

* **MOnTouch**<br />
	ms, 500 by default<br />
	* **delay** : int<br />
	* **touch** : () -> void<br />

* **MDisableHover**<br />

* **MInteractionId**<br />
	Id used in manager.currentInteractionItemID<br />
	* **id** : int<br />

* **MPassClicks**<br />
	Pass clicks to elements below<br />

* **MAdditionalRollOutCheck**<br />
	Additional check for roll out<br />
	Useful in cases when your component translated to different point while mouse inside<br />

* **MMobileForceHover**<br />
	Force hover on mobile<br />

* **TButtonState**<br />

* **MEnabled**<br />
	Disables inner clickable materials in most of the components<br />
	* **enabled** : [Transform](Transform)\<bool\><br />

* **MOnMouseDown**<br />
	* **down** : (**point** : Point, **inside** : bool) -> void<br />

* **MOnMouseUp**<br />
	* **up** : (**point** : Point, **inside** : bool) -> void<br />

* **MInteractionsOnTop**<br />
	Move interactions on top of the component<br />

* **MRightDown**<br />
	* **down** : DynamicBehaviour\<bool\><br />

* **MMiddleDown**<br />
	* **down** : DynamicBehaviour\<bool\><br />

