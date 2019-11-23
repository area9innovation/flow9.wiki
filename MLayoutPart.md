## Flow Wiki<br />

### **MLayoutPart**<br />

* **MAppBar**<br />
	App bar / primary toolbar at the top<br />
	* **content** : [Material](Material)<br />

* **[MNav](MNav)**<br />
	Side nav on the left or right hand side<br />
	* **MLeftNav**<br />
		* **content** : [Material](Material)<br />
		* **expander** : DynamicBehaviour\<bool\><br />
		* **style** : \[ [MNavStyle](MNavStyle) \]<br />

	* **MRightNav**<br />
		* **content** : [Material](Material)<br />
		* **expander** : DynamicBehaviour\<bool\><br />
		* **style** : \[ [MNavStyle](MNavStyle) \]<br />


* **MContent**<br />
	Main area<br />
	* **content** : [Material](Material)<br />

* **MBottomSheet**<br />
	* **content** : (**expanded** : [Transform](Transform)\<bool\>) -> [Material](Material)<br />
	* **style** : \[ [MBottomSheetStyle](MBottomSheetStyle) \]<br />

* **MFloatingContent**<br />
	On top of everything<br />
	* **content** : [Material](Material)<br />

* **MBanner**<br />
	For showing medium-priority messages. Appears on top of the content.<br />
	[Material Guidelines | Banner](https://material.io/design/components/banners.html)<br />
	* **banner** : [Transform](Transform)\<MBannerContent\><br />
	* **enabled** : [Transform](Transform)\<bool\><br />

