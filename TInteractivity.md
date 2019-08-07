## Flow Wiki<br />

### **TInteractivity**<br />


* **TMouseXY**<br />
	Where is the mouse in local x,y coordinates?<br />

	* **point** - DynamicBehaviour\<Point\> <br />


* **TMouseInside**<br />
	Is the mouse inside the child?<br />
	If handle is false, then allow lower-z-order element to handle mouse inside events.<br />
	In other words it is transparent for events. If someone above us handled it, we do<br />
	not change the behaviour even when inside.<br />
	If handle is true, then we handle it when inside, otherwise not.<br />
	ATTENTION: TMouseInside does not work for TRANSPARENT forms in JS-mode<br />

	* **inside** - DynamicBehaviour\<bool\> <br />
	* **handle** - bool <br />


* **TMouseDown**<br />
	Is the mouse pressed down? We respect z-order, and handle this if inside<br />

	* **down** - DynamicBehaviour\<bool\> <br />


* **TMouseDownGhost**<br />
	Same as TMouseDown, except that it allows lower-z-order element to handle mouse<br />
	(in other words it is transparent for events)<br />

	* **down** - DynamicBehaviour\<bool\> <br />


* **TMouseRightDown**<br />
	Is the mouse right button pressed down? We respect z-order, and handle this if inside<br />

	* **down** - DynamicBehaviour\<bool\> <br />


* **TMouseRightDownGhost**<br />
	Same as TMouseMiddleDown, except that it allows lower-z-order element to handle mouse<br />
	(in other words it is transparent for events)<br />

	* **down** - DynamicBehaviour\<bool\> <br />


* **TMouseMiddleDown**<br />
	Is the mouse wheel button pressed down? We respect z-order, and handle this if inside<br />

	* **down** - DynamicBehaviour\<bool\> <br />


* **TMouseMiddleDownGhost**<br />
	Same as TMouseMiddleDown, except that it allows lower-z-order element to handle mouse<br />
	(in other words it is transparent for events)<br />

	* **down** - DynamicBehaviour\<bool\> <br />


* **TRollOver**<br />
	Is the mouse rolled over this form (or any of the children).<br />
	This respects z-order, so only the top-most clip will get this event.<br />
	Does not work on touch devices. Use TMouseInside above for that.<br />

	* **over** - DynamicBehaviour\<bool\> <br />


* **TKeyBroadcast**<br />

	* **pressed** - DynamicBehaviour\<KeyEvent\> <br />


* **TKey**<br />
	Triggered when a key is pressed. There is filter to decide what events are interesting.<br />
	This respects z-order. The top-most interactive that wants the event gets it.<br />
	The pressed-behaviour turns into the key, and then back to "noKey" when the key is released (or auto-repeat kicks in).<br />

	* **pressed** - DynamicBehaviour\<KeyEvent\> <br />
	* **filterFn** - (KeyEvent) -> bool <br />


* **TMouseWheel**<br />
	Is the mouse wheel moved?<br />

	* **delta** - DynamicBehaviour\<double\> <br />


* **TPanGesture**<br />

	* **fn** - (**state** - GestureState, **dx** - double, **dy** - double) -> bool <br />


* **TMouseDownGhostHandleRadiusEvents**<br />
	Same as TMouseDownGhost, except that it handles click radius events on mobile<br />

	* **down** - DynamicBehaviour\<bool\> <br />


* **TPinchGesture**<br />

	* **fn** - (**state** - GestureState, **scale** - double, **dx** - double, **dy** - double) -> bool <br />


* **TFileDrop**<br />
	Makes nested Form to allow any file to be dropped. Provides name and file content as data URL.<br />
	maxFiles is a limit of files should be loaded at one drop. If you do not want to limit set to -1.<br />
	Note: onData 3'rd argument should be called every time when you are ready to receive next chunk.<br />
	mimeTypeRegExpFilter is a regular expression string which applies to each file MIME type. If you don't want to filter just set to empty string.<br />
	Here is MIME Types list https://www.sitepoint.com/web-foundations/mime-types-complete-list/<br />

	* **maxFiles** - int <br />
	* **mimeTypeRegExpFilter** - string <br />
	* **onDone** - (**files** - \[native\]) -> void <br />


* **EventHandler**<br />

