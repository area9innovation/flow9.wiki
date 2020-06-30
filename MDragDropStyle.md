## Flow Wiki<br />

### **MDragDropStyle**<br />

* **MDraggingEnabled**<br />
	* **enabled** : [Transform](Transform)\<bool\><br />

* **MHoveringEnabled**<br />
	* **enabled** : [Transform](Transform)\<bool\><br />

* **MDroppingEnabled**<br />
	* **enabled** : [Transform](Transform)\<bool\><br />

* **MDragging**<br />
	* **dragging** : DynamicBehaviour\<bool\><br />

* **MHoveringId**<br />
	* **hovering** : DynamicBehaviour\<int\><br />

* **MDroppingId**<br />
	* **dropping** : DynamicBehaviour\<int\><br />

* **MOnDrag**<br />
	* **fn** : (**isDragging** : bool) -> void<br />

* **MOnHover**<br />
	Fired once when this MDragDrop is dragged or dropped<br />
	* **fn** : (**id** : int) -> void<br />

* **MOnDrop**<br />
	Fired when another MDragDrop is held over this one<br />
	* **fn** : (**id** : int) -> void<br />

* **TPressed**<br />

* **THovering**<br />

* **MMousePosition**<br />
	Mouse coordinates inside component<br />
	* **point** : DynamicBehaviour\<Point\><br />

* **MLocalMousePosition**<br />
	Fired when another MDragDrop is dropped inside this one<br />
	* **point** : DynamicBehaviour\<Point\><br />

* **MGrabPosition**<br />
	* **point** : DynamicBehaviour\<Point\><br />

* **MDraggingContent**<br />
	* **content** : [Material](Material)<br />

* **MDraggingPlaceholder**<br />
	* **content** : [Material](Material)<br />

* **MContentVisibleOnDrag**<br />
	* **visible** : [Transform](Transform)\<bool\><br />

* **MGrabDelay**<br />
	* **delay** : int<br />

* **MDragLowestPriority**<br />
	300 ms by default<br />
	Handle click events in the content primarily.<br />

* **MDisablePassingClicks**<br />

