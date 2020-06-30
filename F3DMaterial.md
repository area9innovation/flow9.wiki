## Flow Wiki<br />

### **F3DMaterial**<br />

* **F3DMeshBasicMaterial**<br />
	* **color** : int<br />
	* **parameters** : \[ KeyValue \]<br />

* **F3DLineBasicMaterial**<br />
	* **color** : int<br />
	* **parameters** : \[ KeyValue \]<br />

* **F3DPointsMaterial**<br />
	* **color** : int<br />
	* **size** : double<br />
	* **parameters** : \[ KeyValue \]<br />

* **F3DMeshStandardMaterial**<br />
	* **color** : [Transform](Transform)\<int\><br />
	* **parameters** : \[ KeyValue \]<br />

* **F3DMeshNormalMaterial**<br />
	* **color** : int<br />
	* **parameters** : \[ KeyValue \]<br />

* **F3DShaderMaterial**<br />
	* **uniforms** : string<br />
	* **vertexShader** : string<br />
	* **fragmentShader** : string<br />
	* **parameters** : \[ KeyValue \]<br />

* **F3DNativeMaterials**<br />
	* **materials** : native<br />

* **F3DMaterialTexture**<br />
	* **material** : [F3DMaterial](F3DMaterial)<br />
	* **texture** : [F3DTexture](F3DTexture)<br />

* **F3DMaterialAlphaTexture**<br />
	* **material** : [F3DMaterial](F3DMaterial)<br />
	* **texture** : [F3DTexture](F3DTexture)<br />

* **F3DMaterialDisplacementTexture**<br />
	* **material** : [F3DMaterial](F3DMaterial)<br />
	* **texture** : [F3DTexture](F3DTexture)<br />
	* **scale** : [Transform](Transform)\<double\><br />
	* **bias** : [Transform](Transform)\<double\><br />

* **F3DMaterialBumpTexture**<br />
	* **material** : [F3DMaterial](F3DMaterial)<br />
	* **texture** : [F3DTexture](F3DTexture)<br />
	* **scale** : [Transform](Transform)\<double\><br />

* **F3DMaterialOpacity**<br />
	* **material** : [F3DMaterial](F3DMaterial)<br />
	* **opacity** : [Transform](Transform)\<double\><br />

* **F3DMaterialVisible**<br />
	* **material** : [F3DMaterial](F3DMaterial)<br />
	* **visible** : [Transform](Transform)\<bool\><br />

