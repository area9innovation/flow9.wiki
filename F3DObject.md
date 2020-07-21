## Flow Wiki<br />

### **F3DObject**<br />

* **[F3DScene](F3DScene)**<br />
	* **objects** : [Transform](Transform)\<\[ [F3DObject](F3DObject) \]\><br />

* **[F3DSceneDeferred](F3DSceneDeferred)**<br />
	* **objects** : [Transform](Transform)\<\[ [F3DObject](F3DObject) \]\><br />
	* **delay** : [Transform](Transform)\<int\><br />
	* **duration** : [Transform](Transform)\<int\><br />

* **[F3DMutable](F3DMutable)**<br />
	* **object** : [Transform](Transform)\<[F3DObject](F3DObject)\><br />

* **[F3DConstruct](F3DConstruct)**<br />
	* **constructors** : \[ () -> () -> void \]<br />
	* **object** : [F3DObject](F3DObject)<br />

* **[F3DName](F3DName)**<br />
	* **object** : [F3DObject](F3DObject)<br />
	* **name** : [Transform](Transform)\<string\><br />

* **[F3DVisible](F3DVisible)**<br />
	* **object** : [F3DObject](F3DObject)<br />
	* **visible** : [Transform](Transform)\<bool\><br />

* **[F3DAlpha](F3DAlpha)**<br />
	* **object** : [F3DObject](F3DObject)<br />
	* **alpha** : [Transform](Transform)\<double\><br />

* **[F3DLocalPosition](F3DLocalPosition)**<br />
	* **object** : [F3DObject](F3DObject)<br />
	* **point** : [Transform](Transform)\<Point3D\><br />

* **[F3DLocalRotation](F3DLocalRotation)**<br />
	* **object** : [F3DObject](F3DObject)<br />
	* **point** : [Transform](Transform)\<Point3D\><br />

* **[F3DLocalScale](F3DLocalScale)**<br />
	* **object** : [F3DObject](F3DObject)<br />
	* **point** : [Transform](Transform)\<Point3D\><br />

* **[F3DLookAt](F3DLookAt)**<br />
	* **object** : [F3DObject](F3DObject)<br />
	* **point** : [Transform](Transform)\<Point3D\><br />
	* **update** : DynamicBehaviour\<bool\><br />

* **[F3DLocalMatrix](F3DLocalMatrix)**<br />
	* **object** : [F3DObject](F3DObject)<br />
	* **matrix** : [Transform](Transform)\<\[ double \]\><br />

* **[F3DWorldMatrix](F3DWorldMatrix)**<br />
	* **object** : [F3DObject](F3DObject)<br />
	* **matrix** : [Transform](Transform)\<\[ double \]\><br />

* **[F3DOnLoad](F3DOnLoad)**<br />
	* **object** : [F3DObject](F3DObject)<br />
	* **onLoad** : (native) -> void<br />

* **[F3DInspectLocalRotation](F3DInspectLocalRotation)**<br />
	* **object** : [F3DObject](F3DObject)<br />
	* **point** : DynamicBehaviour\<Point3D\><br />
	* **enabled** : [Transform](Transform)\<bool\><br />

* **[F3DInspectLocalPosition](F3DInspectLocalPosition)**<br />
	* **object** : [F3DObject](F3DObject)<br />
	* **point** : DynamicBehaviour\<Point3D\><br />
	* **enabled** : [Transform](Transform)\<bool\><br />

* **[F3DInspectLocalScale](F3DInspectLocalScale)**<br />
	* **object** : [F3DObject](F3DObject)<br />
	* **point** : DynamicBehaviour\<Point3D\><br />
	* **enabled** : [Transform](Transform)\<bool\><br />

* **[F3DInspectWorldPosition](F3DInspectWorldPosition)**<br />
	* **object** : [F3DObject](F3DObject)<br />
	* **point** : DynamicBehaviour\<Point3D\><br />
	* **enabled** : [Transform](Transform)\<bool\><br />

* **[F3DInspectStagePosition](F3DInspectStagePosition)**<br />
	* **object** : [F3DObject](F3DObject)<br />
	* **point** : DynamicBehaviour\<Point\><br />
	* **enabled** : [Transform](Transform)\<bool\><br />

* **[F3DInspectBoundingSphereCenter](F3DInspectBoundingSphereCenter)**<br />
	* **object** : [F3DObject](F3DObject)<br />
	* **point** : DynamicBehaviour\<Point3D\><br />
	* **enabled** : [Transform](Transform)\<bool\><br />

* **[F3DInspectBoundingSphereMin](F3DInspectBoundingSphereMin)**<br />
	* **object** : [F3DObject](F3DObject)<br />
	* **point** : DynamicBehaviour\<Point3D\><br />
	* **enabled** : [Transform](Transform)\<bool\><br />

* **[F3DInspectBoundingSphereMax](F3DInspectBoundingSphereMax)**<br />
	* **object** : [F3DObject](F3DObject)<br />
	* **point** : DynamicBehaviour\<Point3D\><br />
	* **enabled** : [Transform](Transform)\<bool\><br />

* **[F3DInspectLocalMatrix](F3DInspectLocalMatrix)**<br />
	* **object** : [F3DObject](F3DObject)<br />
	* **matrix** : DynamicBehaviour\<\[ double \]\><br />
	* **enabled** : [Transform](Transform)\<bool\><br />

* **[F3DInspectWorldMatrix](F3DInspectWorldMatrix)**<br />
	* **object** : [F3DObject](F3DObject)<br />
	* **matrix** : DynamicBehaviour\<\[ double \]\><br />
	* **enabled** : [Transform](Transform)\<bool\><br />

* **[F3DCamera](F3DCamera)**<br />
	* **F3DPerspectiveCamera**<br />
		* **fov** : [Transform](Transform)\<double\><br />
		* **aspect** : [Transform](Transform)\<double\><br />
		* **near** : [Transform](Transform)\<double\><br />
		* **far** : [Transform](Transform)\<double\><br />

	* **F3DOrthographicCamera**<br />
		* **width** : [Transform](Transform)\<double\><br />
		* **height** : [Transform](Transform)\<double\><br />
		* **near** : [Transform](Transform)\<double\><br />
		* **far** : [Transform](Transform)\<double\><br />
		* **zoom** : [Transform](Transform)\<double\><br />


* **[F3DLight](F3DLight)**<br />
	* **F3DPointLight**<br />
		* **color** : [Transform](Transform)\<int\><br />
		* **intensity** : [Transform](Transform)\<double\><br />
		* **distance** : [Transform](Transform)\<double\><br />
		* **decayAmount** : [Transform](Transform)\<double\><br />

	* **F3DSpotLight**<br />
		* **color** : [Transform](Transform)\<int\><br />
		* **intensity** : [Transform](Transform)\<double\><br />
		* **distance** : [Transform](Transform)\<double\><br />
		* **angle** : [Transform](Transform)\<double\><br />
		* **penumbra** : [Transform](Transform)\<double\><br />
		* **decayAmount** : [Transform](Transform)\<double\><br />

	* **F3DAmbientLight**<br />
		* **color** : [Transform](Transform)\<int\><br />
		* **intensity** : [Transform](Transform)\<double\><br />


* **[F3DMesh](F3DMesh)**<br />
	* **geometry** : [F3DGeometry](F3DGeometry)<br />
	* **materials** : \[ [F3DMaterial](F3DMaterial) \]<br />
	* **parameters** : \[ KeyValue \]<br />

* **[F3DInstancedMesh](F3DInstancedMesh)**<br />
	* **geometry** : [F3DGeometry](F3DGeometry)<br />
	* **materials** : \[ [F3DMaterial](F3DMaterial) \]<br />
	* **parameters** : \[ KeyValue \]<br />
	* **count** : int<br />
	* **fn** : (**id** : int, **object** : [F3DObject](F3DObject)) -> [F3DObject](F3DObject)<br />

* **[F3DLine](F3DLine)**<br />
	* **geometry** : [F3DGeometry](F3DGeometry)<br />
	* **materials** : \[ [F3DMaterial](F3DMaterial) \]<br />
	* **parameters** : \[ KeyValue \]<br />

* **[F3DLineSegments](F3DLineSegments)**<br />
	* **geometry** : [F3DGeometry](F3DGeometry)<br />
	* **materials** : \[ [F3DMaterial](F3DMaterial) \]<br />
	* **parameters** : \[ KeyValue \]<br />

* **[F3DPoints](F3DPoints)**<br />
	* **geometry** : [F3DGeometry](F3DGeometry)<br />
	* **materials** : \[ [F3DMaterial](F3DMaterial) \]<br />
	* **parameters** : \[ KeyValue \]<br />

* **[F3DInstancedGeometry](F3DInstancedGeometry)**<br />
	* **geometry** : [F3DGeometry](F3DGeometry)<br />
	* **fn** : (**geometry** : [F3DGeometry](F3DGeometry)) -> [F3DObject](F3DObject)<br />

* **[F3DTransformControls](F3DTransformControls)**<br />
	* **object** : [F3DObject](F3DObject)<br />
	* **enabled** : DynamicBehaviour\<bool\><br />

* **[F3DLoader](F3DLoader)**<br />
	* **objUrl** : string<br />
	* **mtlUrl** : string<br />

* **[F3DGLTFLoader](F3DGLTFLoader)**<br />
	* **url** : string<br />
	* **onAnimation** : (\[ F3DAnimation \]) -> void<br />
	* **onError** : (string) -> [F3DObject](F3DObject)<br />

* **[F3DSceneLoader](F3DSceneLoader)**<br />
	* **url** : string<br />

* **[F3DChildren](F3DChildren)**<br />
	* **object** : [F3DObject](F3DObject)<br />
	* **fn** : ([F3DNative](F3DNative)) -> void<br />

* **[F3DNative](F3DNative)**<br />
	* **F3DNativeObject**<br />
		* **object** : native<br />

	* **F3DNativeScene**<br />
		* **scene** : native<br />
		* **objects** : [Transform](Transform)\<\[ [F3DNative](F3DNative) \]\><br />

	* **F3DNativeMutable**<br />
		* **object** : [Transform](Transform)\<[F3DNative](F3DNative)\><br />

	* **F3DNativeOnLoad**<br />
		* **object** : [F3DNative](F3DNative)<br />
		* **onLoad** : (native) -> void<br />

	* **[F3DEmpty](F3DEmpty)**<br />


* **[F3DJsonObject](F3DJsonObject)**<br />
	* **json** : string<br />

* **[F3DObject2Json](F3DObject2Json)**<br />
	* **object** : [F3DObject](F3DObject)<br />
	* **jsonFn** : ref Maybe\<(**includeCamera** : bool) -> string\><br />

* **[F3DBoxHelper](F3DBoxHelper)**<br />
	* **object** : [F3DObject](F3DObject)<br />
	* **enabled** : DynamicBehaviour\<bool\><br />

* **[F3DAxesHelper](F3DAxesHelper)**<br />
	* **size** : double<br />

* **[F3DGridHelper](F3DGridHelper)**<br />
	* **size** : double<br />
	* **divisions** : int<br />
	* **colorCenterLine** : int<br />
	* **colorGrid** : int<br />

* **[F3DVertexNormalsHelper](F3DVertexNormalsHelper)**<br />
	* **object** : [F3DObject](F3DObject)<br />
	* **size** : double<br />
	* **color** : int<br />
	* **lineWidth** : double<br />

* **[F3DInteractive](F3DInteractive)**<br />
	* **object** : [F3DObject](F3DObject)<br />
	* **listeners** : \[ [F3DEventHandler](F3DEventHandler) \]<br />
	* **enabled** : [Transform](Transform)\<bool\><br />

* **[F3DLOD](F3DLOD)**<br />
	* **levels** : \[ Pair\<double, [F3DObject](F3DObject)\> \]<br />

* **[F3DGLTFExporter](F3DGLTFExporter)**<br />
	* **object** : [F3DObject](F3DObject)<br />
	* **exportFn** : (string) -> void<br />
	* **parameters** : \[ KeyValue \]<br />

* **[F3DObjectParameters](F3DObjectParameters)**<br />
	* **object** : [F3DObject](F3DObject)<br />
	* **parameters** : \[ KeyValue \]<br />

* **[F3DObjectMaterialParameters](F3DObjectMaterialParameters)**<br />
	* **object** : [F3DObject](F3DObject)<br />
	* **parameters** : \[ KeyValue \]<br />

* **[F3DEmpty](F3DEmpty)**<br />

* **F3DIf** -> [F3DObject](F3DObject)<br />
	* **condition** : [Transform](Transform)\<bool\><br />
	* **then** : [F3DObject](F3DObject)<br />
	* **elset** : [F3DObject](F3DObject)<br />

* **F3DSelect** -> [F3DObject](F3DObject)<br />
	* **t** : [Transform](Transform)\<?\><br />
	* **fn** : (?) -> [F3DObject](F3DObject)<br />

* **F3DSelect2** -> [F3DObject](F3DObject)<br />
	* **t1** : [Transform](Transform)\<?\><br />
	* **t2** : [Transform](Transform)\<??\><br />
	* **fn** : (?, ??) -> [F3DObject](F3DObject)<br />

* **F3DSelect3** -> [F3DObject](F3DObject)<br />
	* **t1** : [Transform](Transform)\<?\><br />
	* **t2** : [Transform](Transform)\<??\><br />
	* **t3** : [Transform](Transform)\<???\><br />
	* **fn** : (?, ??, ???) -> [F3DObject](F3DObject)<br />

* **F3DShow** -> [F3DObject](F3DObject)<br />
	* **object** : [F3DObject](F3DObject)<br />
	* **show** : [Transform](Transform)\<bool\><br />

