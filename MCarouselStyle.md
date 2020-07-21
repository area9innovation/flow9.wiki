## Flow Wiki<br />

### **MCarouselStyle**<br />

* **MCarouselItemSpan**<br />
	* **span** : int<br />

* **MBackgroundStyle**<br />
	Background style of the popup<br />
	* **style** : \[ [TGraphicsStyle](TGraphicsStyle) \]<br />

* **MCarouselTextColor**<br />
	defaults to 1<br />
	* **color** : [MThemeColor](MThemeColor)<br />

* **MCarouselFooterColor**<br />
	defaults to MWhite<br />
	* **color** : [MThemeColor](MThemeColor)<br />

* **MCarouselFooterOpacity**<br />
	defaults to MGray(900)<br />
	* **opacity** : double<br />

* **MCarouselButtonsColor**<br />
	defaults to 0.8<br />
	* **color** : [MThemeColor](MThemeColor)<br />

* **MNoProgress**<br />
	Disable first and last chevrons. Doesn`t work for loop scroll.<br />

* **MProgressAtBottom**<br />
	hide progress circles<br />

* **MProgressColors**<br />
	progress circles at the bottom of carousel<br />
	* **active** : [MThemeColor](MThemeColor)<br />
	* **inactive** : [MThemeColor](MThemeColor)<br />

* **MNoChevrons**<br />
	useful in case buttons not visible on white images, defaults to MWhite<br />

* **MEnabled**<br />
	Disables inner clickable materials in most of the components<br />
	* **enabled** : [Transform](Transform)\<bool\><br />

* **MDuration**<br />
	* **duration** : [Transform](Transform)\<double\><br />

* **MCarouselNoContentScaling**<br />

* **MCarouselEnableArrows**<br />
	* **ignoreFocus** : bool<br />

* **MCarouselCustomPanning**<br />
	'shiftX' is a total horizontal shift, not delta. Change of 'mousedown' from true to false fires animated end of panning -<br />
	similar to user's mousedown<br />
	* **shiftX** : DynamicBehaviour\<double\><br />
	* **mousedown** : DynamicBehaviour\<bool\><br />

* **MLoopScroll**<br />

* **MIconSize**<br />
	Width and height of the icon<br />
	24px by default<br />
	* **size** : double<br />

* **MCarouselContentZoom**<br />
	* **min** : double<br />
	* **max** : double<br />
	* **step** : double<br />

* **MCarouselMaximize**<br />
	* **maximized** : DynamicBehaviour\<bool\><br />
	* **style** : \[ [MCarouselMaximizeStyle](MCarouselMaximizeStyle) \]<br />

* **TCurrentInteractive**<br />
	* **current** : DynamicBehaviour\<Maybe\<bool\>\><br />

* **MCarouselHeightByContent**<br />
	Ignore golden ratio and available height, crop by maximum content height instead.<br />

* **MCarouselDisableSideChevrons**<br />
	hide navigation buttons<br />

