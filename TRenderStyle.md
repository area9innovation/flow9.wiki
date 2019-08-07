## Flow Wiki<br />

### **TRenderStyle**<br />


* **Stylesheet**<br />

* **TDpif**<br />

	* **dpif** - double <br />


* **TStageWH**<br />

	* **width** - double <br />
	* **height** - double <br />


* **TInspectStageWH**<br />

	* **wh** - DynamicBehaviour\<WidthHeight\> <br />


* **TInspectDpiFactor**<br />

	* **factor** - DynamicBehaviour\<Factor\> <br />


* **TGrabSnapshot**<br />
	Call back with grab snapshot function. This can be used to get a snapshot of what is currently on the screen.<br />
	Return a disposer. Call this when tropic is destroyed(when called disposer).<br />

	* **grabFn** - (() -> [Tropic](Tropic)) -> () -> void <br />


