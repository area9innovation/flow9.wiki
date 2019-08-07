## Flow Wiki<br />

### **TScrollableState**<br />


* **TScrollRect**<br />
	If you need to control the area<br />

	* **x** - DynamicBehaviour\<double\> <br />
	* **y** - DynamicBehaviour\<double\> <br />
	* **width** - DynamicBehaviour\<double\> <br />
	* **height** - DynamicBehaviour\<double\> <br />


* **TScrollOffset**<br />
	If you need to control the position<br />

	* **t** - [Behaviour](Behaviour)\<[Tropic](Tropic)\> <br />


* **TAnimate**<br />
	If scrolling should animate.<br />

	* **tension** - double <br />
	* **friction** - double <br />


* **TScrollInspect**<br />
	explicitely inspect the size of the content to make sure scroll bars are visible when both TScrollable and its content form rely on TFillXY(). Inspired by case 38798.<br />



* **TStickToEdge**<br />
	pushes the scrollbars to egdes of the screen<br />



