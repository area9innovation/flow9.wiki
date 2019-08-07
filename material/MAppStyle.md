## Flow Wiki<br />

### **MAppStyle**<br />

Bottom sheet, which is normally hidden. Works for mobile only.<br />

* **[MComponentGroupState](MComponentGroupState)**<br />

* **MNoScroll**<br />
	Do not add a scroller for the content area<br />



* **MSwipeLeft**<br />
	gapLength - distance from the left or right of the screen where swipe is enabled<br />
	enabled - for swipe disabling in some cases (dialog or loading screens for example)<br />

	* **gapLength** - [Transform](Transform)\<double\> <br />
	* **enabled** - [Transform](Transform)\<bool\> <br />


* **MSwipeRight**<br />

	* **gapLength** - [Transform](Transform)\<double\> <br />
	* **enabled** - [Transform](Transform)\<bool\> <br />


* **TScrollInspectVisible**<br />

* **MAppStructureFlexible**<br />
	Change sidenav position corresponding to available width<br />
	MEnabled - turn this on or off (default: const(true))<br />
	MShowExpander - should the expander toggle be visible when available width is more than required and sidenav is persistant (default: const(false))<br />
	MShowToolbar - should the toolbar be visible when available width is more than required and sidenav is persistant (default: const(true))<br />
	MWidth - required width to make sidenav persistent (default: 1296.)<br />
	MPersistent - monitor current sidenav state based on available width<br />
	It is advised to use default values<br />

	* **style** - \[[MAppStructureFlexibleStyle](MAppStructureFlexibleStyle)\] <br />


* **MFloatingToolbar**<br />
	Hides toolbar on scrolling down and shows it on scrolling up. Works only for mobile.<br />



* **MExtendedAppBar**<br />
	Extends toolbar by swiping down, when you are on the top of the screen. Default max height is 128.<br />

	* **style** - \[[MExtendedAppBarStyle](MExtendedAppBarStyle)\] <br />


* **MAppWH**<br />
	Size of the MAppStructure<br />

	* **wh** - DynamicBehaviour\<WidthHeight\> <br />


* **MContentMaxWidth**<br />
	Specify max width of the MContent after which it's scaled up<br />
	See MZoomMaxWidth for more info<br />

	* **maxWidth** - [Transform](Transform)\<double\> <br />


