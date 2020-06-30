## Flow Wiki<br />

### **F3DBufferGeometry**<br />

* **F3DSphereBufferGeometry**<br />
	* **radius** : double<br />
	* **widthSegments** : int<br />
	* **heightSegments** : int<br />
	* **phiStart** : double<br />
	* **phiLength** : double<br />
	* **thetaStart** : double<br />
	* **thetaLength** : double<br />
	* **addGroups** : (**geometryLength** : int, **materialsLength** : int) -> \[ F3DBufferGeometryGroup \]<br />
	* **attributes** : Maybe\<F3DBufferGeometryAttributes\><br />

* **F3DCylinderBufferGeometry**<br />
	* **radiusTop** : double<br />
	* **radiusBottom** : double<br />
	* **height** : double<br />
	* **radialSegments** : int<br />
	* **heightSegments** : int<br />
	* **openEnded** : bool<br />
	* **thetaStart** : double<br />
	* **thetaLength** : double<br />
	* **addGroups** : (**geometryLength** : int, **materialsLength** : int) -> \[ F3DBufferGeometryGroup \]<br />
	* **attributes** : Maybe\<F3DBufferGeometryAttributes\><br />

* **F3DBoxBufferGeometry**<br />
	* **width** : double<br />
	* **height** : double<br />
	* **depth** : double<br />
	* **widthSegments** : int<br />
	* **heightSegments** : int<br />
	* **depthSegments** : int<br />
	* **addGroups** : (**geometryLength** : int, **materialsLength** : int) -> \[ F3DBufferGeometryGroup \]<br />
	* **attributes** : Maybe\<F3DBufferGeometryAttributes\><br />

* **F3DShapeBufferGeometry**<br />
	* **path** : \[\[ Point \]\]<br />
	* **addGroups** : (**geometryLength** : int, **materialsLength** : int) -> \[ F3DBufferGeometryGroup \]<br />
	* **attributes** : Maybe\<F3DBufferGeometryAttributes\><br />

* **F3DBufferFromGeometry**<br />
	* **geometry** : [F3DGeometry](F3DGeometry)<br />
	* **parameters** : \[ KeyValue \]<br />

