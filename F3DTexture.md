## Flow Wiki<br />

### **F3DTexture**<br />

* **F3DTextureLoader**<br />
	* **url** : string<br />
	* **onLoad** : () -> void<br />
	* **enabled** : [Transform](Transform)\<bool\><br />
	* **parameters** : \[ KeyValue \]<br />

* **F3DTexturesLoader**<br />
	Picks one or other depending on supported by device format<br />
	* **image** : string<br />
	* **dds** : string<br />
	* **pvr** : string<br />
	* **onLoad** : () -> void<br />
	* **enabled** : [Transform](Transform)\<bool\><br />
	* **parameters** : \[ KeyValue \]<br />

* **F3DCubeTextureLoader**<br />
	* **px** : string<br />
	* **nx** : string<br />
	* **py** : string<br />
	* **ny** : string<br />
	* **pz** : string<br />
	* **nz** : string<br />
	* **onLoad** : () -> void<br />
	* **parameters** : \[ KeyValue \]<br />

* **F3DDataTexture**<br />
	* **data** : \[ int \]<br />
	* **width** : int<br />
	* **height** : int<br />
	* **parameters** : \[ KeyValue \]<br />

* **F3DFFormTexture**<br />
	* **fform** : [FForm](FForm)<br />
	* **parameters** : \[ KeyValue \]<br />

* **F3DTextureRotation**<br />
	* **texture** : [F3DTexture](F3DTexture)<br />
	* **rotation** : [Transform](Transform)\<double\><br />

* **F3DTextureOffset**<br />
	* **texture** : [F3DTexture](F3DTexture)<br />
	* **point** : [Transform](Transform)\<Point\><br />

* **F3DTextureMutable**<br />
	* **texture** : [Transform](Transform)\<[F3DTexture](F3DTexture)\><br />

* **F3DTextureConstruct**<br />
	* **constructors** : \[ () -> () -> void \]<br />
	* **texture** : [F3DTexture](F3DTexture)<br />

