## Flow Wiki<br />

### **MSwipeState**<br />

* **MOnSwipeDown**<br />
	* **onSwipe** : (**point** : Point, **delta** : Point) -> bool<br />

* **MOnSwipeUp**<br />
	* **onSwipe** : (**point** : Point, **delta** : Point) -> bool<br />

* **MOnSwipeLeft**<br />
	* **onSwipe** : (**point** : Point, **delta** : Point) -> bool<br />

* **MOnSwipeRight**<br />
	* **onSwipe** : (**point** : Point, **delta** : Point) -> bool<br />

* **MOnSwipe**<br />
	* **fn** : (**swiping** : bool) -> void<br />

* **TCurrentInteractive**<br />
	* **current** : DynamicBehaviour\<Maybe\<bool\>\><br />

* **TPressed**<br />

* **MEnabled**<br />
	Disables inner clickable materials in most of the components<br />
	* **enabled** : [Transform](Transform)\<bool\><br />

* **MSwipeGap**<br />
	* **gap** : double<br />

* **MInteractionsOnTop**<br />
	Move interactions on top of the component<br />

