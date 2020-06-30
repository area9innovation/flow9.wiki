## Flow Wiki<br />

### **F3DStageStyle**<br />

* **F3DIgnoreMouseEvents**<br />

* **F3DExportScene**<br />
	* **fn** : ref Maybe\<(**includeCamera** : bool) -> string\><br />

* **F3DTransformControlsEnabled**<br />
	* **enabled** : [Transform](Transform)\<bool\><br />

* **F3DAttachTransformControls**<br />
	const(false) by default, doesn't affect F3DTransformControls<br />
	* **fn** : ref (**clip** : native, **attach** : bool) -> void<br />

* **F3DCameraDistance**<br />
	* **min** : double<br />
	* **max** : double<br />

* **F3DOrbitControlsParameters**<br />
	min = 0.0, max = 1000.0 by default<br />
	* **parameters** : \[ KeyValue \]<br />

* **F3DOrbitControlsEnabled**<br />
	* **enabled** : [Transform](Transform)\<bool\><br />

* **F3DLoading**<br />
	* **loading** : DynamicBehaviour\<bool\><br />

* **F3DGetLoadingManager**<br />
	* **fn** : (**loadingManager** : F3DLoadingManager) -> void<br />

* **M3DEditorCameraDistance** -> [F3DStageStyle](F3DStageStyle)<br />
	Get or set camera position<br />
	* **minDistance** : double<br />
	* **maxDistance** : double<br />

