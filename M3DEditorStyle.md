## Flow Wiki<br />

### **M3DEditorStyle**<br />

* **M3DEditorCamera**<br />
	* **camera** : [F3DObject](F3DObject)<br />

* **M3DEditorCameraPosition**<br />
	Editor initial camera<br />
	* **position** : DynamicBehaviour\<Point3D\><br />

* **M3DEditorStageSize**<br />
	* **wh** : DynamicBehaviour\<WidthHeight\><br />

* **M3DEditorScene**<br />
	Inspect stage size<br />
	* **scene** : DynamicBehaviour\<Maybe\<[F3DObject](F3DObject)\>\><br />

* **M3DEditorTree**<br />
	Inspect or update currently loaded scene<br />
	* **tree** : DynamicBehaviour\<[Transform](Transform)\<\[ MTreeNode\<string\> \]\>\><br />

* **M3DEditorTreeOrder**<br />
	Inspect MTree created for currently loaded scene<br />
	* **treeOrder** : DynamicBehaviour\<\[ MTreeOrderNode\<string\> \]\><br />

* **M3DEditorSelected**<br />
	Inspect MTree order created for currently loaded scene<br />
	* **selected** : DynamicBehaviour\<Maybe\<native\>\><br />

* **M3DEditorAxesVisible**<br />
	Inspect or update currently selected 3d object<br />
	* **visible** : DynamicBehaviour\<bool\><br />

* **M3DEditorGridVisible**<br />
	Inspect or update guide axes visibility<br />
	* **visible** : DynamicBehaviour\<bool\><br />

* **M3DEditorBoxesVisible**<br />
	Inspect or update guide grid visibility<br />
	* **visible** : DynamicBehaviour\<bool\><br />

* **M3DEditorInteractive**<br />
	Switch between perspective and orthographic camera<br />
	* **interactive** : DynamicBehaviour\<bool\><br />

* **M3DEditorLoadFn**<br />
	Enable or disable orbit controls<br />
	* **fn** : ((**sceneJson** : string) -> void) -> void<br />

* **M3DEditorSaveFn**<br />
	Fn called in "Open Scene" menu item, default is openFileDialog<br />
	* **fn** : (**sceneJson** : string) -> void<br />

* **M3DEditorExportFn**<br />
	Fn called in "Save Scene" menu item, default is saveFileClient<br />
	* **fn** : ref Maybe\<(**includeCamera** : bool) -> string\><br />

* **M3DEditorObjectPropertiesFn**<br />
	Fn to obtain current scene Json<br />
	* **fn** : ref Maybe\<(**object3d** : native) -> \[ Pair\<string, [Material](Material)\> \]\><br />

* **M3DEditorGeometryPropertiesFn**<br />
	Fn to obtain properties for any 3d object<br />
	* **fn** : ref Maybe\<(**object3d** : native) -> \[ Pair\<string, [Material](Material)\> \]\><br />

* **M3DEditorMaterialPropertiesFn**<br />
	Fn to obtain geometry properties for any 3d object<br />
	* **fn** : ref Maybe\<(**object3d** : native) -> [Transform](Transform)\<\[ Pair\<string, [Material](Material)\> \]\>\><br />

* **M3DEditorParseFn**<br />
	Fn to obtain material properties for any 3d object<br />
	* **fn** : (**scene** : [F3DNative](F3DNative)) -> void<br />

* **[F3DStageStyle](F3DStageStyle)**<br />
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


