## Flow Wiki<br />

### **TTweakStyle**<br />

* **TFillZoom**<br />
	Zoom to fill the resulting area. If crop is true, the excess area is removed<br />
	* **crop** : bool<br />

* **TFitZoom**<br />
	Zoom to fit, filling with empty space if keepAspect is given<br />
	If crop is true crops size to scaled content and doesn't translate it<br />
	* **keepAspect** : bool<br />
	* **crop** : bool<br />

* **TAlign**<br />
	How to align the content in the size, when there is excess space<br />
	* **xalign** : [Transform](Transform)\<double\><br />
	* **yalign** : [Transform](Transform)\<double\><br />

* **TSnapSize**<br />
	Ceils the size to the nearest multiple of the snap size<br />
	ceil - should snapped size be bigger or smaller than given<br />
	* **xsnap** : double<br />
	* **ysnap** : double<br />
	* **ceil** : bool<br />

* **TFillScale**<br />
	Override zoom factor (will be used if it is more than automatically calculated)<br />
	* **scale** : [Transform](Transform)\<double\><br />

* **TTweakNoLeftTopLimit**<br />
	Do not pin content to left top box corner if content is bigger that box<br />

