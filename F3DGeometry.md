## Flow Wiki<br />

### **F3DGeometry**<br />

* **F3DPlaneGeometry**<br />
	* **width** : double<br />
	* **height** : double<br />
	* **widthSegments** : int<br />
	* **heightSegments** : int<br />

* **F3DBoxGeometry**<br />
	* **width** : double<br />
	* **height** : double<br />
	* **depth** : double<br />
	* **widthSegments** : int<br />
	* **heightSegments** : int<br />
	* **depthSegments** : int<br />

* **F3DSphereGeometry**<br />
	* **radius** : double<br />
	* **widthSegments** : int<br />
	* **heightSegments** : int<br />
	* **phiStart** : double<br />
	* **phiLength** : double<br />
	* **thetaStart** : double<br />
	* **thetaLength** : double<br />

* **F3DCircleGeometry**<br />
	* **radius** : double<br />
	* **segments** : int<br />
	* **thetaStart** : double<br />
	* **thetaLength** : double<br />

* **F3DConeGeometry**<br />
	* **radius** : double<br />
	* **height** : double<br />
	* **radialSegments** : int<br />
	* **heightSegments** : int<br />
	* **openEnded** : bool<br />
	* **thetaStart** : double<br />
	* **thetaLength** : double<br />

* **F3DCylinderGeometry**<br />
	* **radiusTop** : double<br />
	* **radiusBottom** : double<br />
	* **height** : double<br />
	* **radialSegments** : int<br />
	* **heightSegments** : int<br />
	* **openEnded** : bool<br />
	* **thetaStart** : double<br />
	* **thetaLength** : double<br />

* **F3DShapeGeometry**<br />
	* **pathes** : \[\[ Point \]\]<br />

* **F3DVertexGeometry**<br />
	* **vertices** : \[ Point \]<br />

* **F3DShapeGeometry3D**<br />
	* **path** : \[ Point3D \]<br />

* **F3DVertexGeometry3D**<br />
	* **vertices** : \[ Point3D \]<br />

* **F3DEdgesGeometry**<br />
	* **geometry** : [F3DGeometry](F3DGeometry)<br />

* **F3DWireframeGeometry**<br />
	* **geometry** : [F3DGeometry](F3DGeometry)<br />

* **F3DNativeGeometry**<br />
	* **geometry** : native<br />

* **F3DModifyGeometryVertices**<br />
	* **geometry** : [F3DGeometry](F3DGeometry)<br />
	* **modifyFn** : (Point3D) -> Point3D<br />

* **F3DGeometryTesselate**<br />
	* **geometry** : [F3DGeometry](F3DGeometry)<br />
	* **distance** : double<br />
	* **iterations** : int<br />

* **F3DGeometrySimplify**<br />
	* **geometry** : [F3DGeometry](F3DGeometry)<br />
	* **countFn** : (**initial** : int) -> int<br />

* **F3DGeometryMatrix**<br />
	* **geometry** : [F3DGeometry](F3DGeometry)<br />
	* **matrix** : [Transform](Transform)\<\[ double \]\><br />

* **[F3DBufferGeometry](F3DBufferGeometry)**<br />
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


