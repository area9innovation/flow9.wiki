## Flow Wiki<br />

### **MRenderStyle**<br />

* **[TRenderStyle](TRenderStyle)**<br />
* **Stylesheet**<br />

	* **TDpif**<br />
		* **dpif** : double<br />

	* **TStageWH**<br />
		* **width** : double<br />
		* **height** : double<br />

	* **TInspectStageWH**<br />
		* **wh** : DynamicBehaviour\<WidthHeight\><br />

	* **TInspectDpiFactor**<br />
		* **factor** : DynamicBehaviour\<Factor\><br />

	* **TGrabSnapshot**<br />
		Call back with grab snapshot function. This can be used to get a snapshot of what is currently on the screen.<br />
		Return a disposer. Call this when tropic is destroyed(when called disposer).<br />
		* **grabFn** : (() -> [Tropic](Tropic)) -> () -> void<br />


* **MFeedbackOptions**<br />
	* **jwt** : string<br />
	* **saveFeedback** : (**manager** : MaterialManager, **screen** : [Tropic](Tropic), **closeWhen** : DynamicBehaviour\<bool\>) -> void<br />
	* **showFeedbacks** : (**manager** : MaterialManager, **closeWhen** : DynamicBehaviour\<bool\>) -> void<br />

* **MCaptureKeys**<br />
	All MCapture... styles would be added automatically when you create material_manager<br />
	capture all key pressed<br />
	press ctrl-i: show iscript panel<br />
	press ctrl-shift-s: grab snapshot and open save dialog<br />
	press ctrl-shift-d: open dialog to show all feedbeks<br />
	press tab: change MaterialManager.focus<br />
	* **capture** : (**manager** : MaterialManager) -> [Tropic](Tropic)<br />

* **MCaptureLongTouch**<br />
	long touch (1500 ms) in left bottom corner: grab snapshot and open save dialog<br />
	* **capture** : (**manager** : MaterialManager) -> [Tropic](Tropic)<br />

* **MCaptureMouse**<br />
	Clicks "outside" reset focus. Works if used MScroll/TScroll has style TScrollDontHandle<br />
	* **capture** : (**manager** : MaterialManager) -> [Tropic](Tropic)<br />

* **MaterialTheme**<br />
	* **palette** : MaterialPalette<br />
	* **shape** : MaterialShapeManager<br />
	* **type** : MaterialFontManager<br />
	* **enableAnimations** : bool<br />
	* **enableRipple** : bool<br />

* **MFocusEnabled**<br />
	Enable or disable shortcuts and keys for focus, theme changer and feedback snapshots.<br />
	* **enabled** : [Transform](Transform)\<bool\><br />

* **MThemeChangerEnabled**<br />
	* **enabled** : [Transform](Transform)\<bool\><br />

* **MFeedbackSnapshotEnabled**<br />
	* **enabled** : [Transform](Transform)\<bool\><br />

* **SetRTL**<br />

* **MForceRenderOnLangChangedEnabled**<br />
	* **enabled** : DynamicBehaviour\<bool\><br />

