## Flow Wiki<br />

### **MFixedRowStyle**<br />

* **[TGraphicsStyle](TGraphicsStyle)**<br />
* **GraphicsStyle**<br />

	* **[TCssStyle](TCssStyle)**<br />
		* **TStyle**<br />
			* **name** : string<br />

		* **TStyleWithSelector**<br />
			* **name** : string<br />
			* **selector** : string<br />



* **MOnClick**<br />
	Only one type of MOnClick* is called when several conflicting styles are used.<br />
	For example if button has MOnClick and MOnTripleClick, only MOnTripleClick on triple click.<br />
	If click starts some async task, then consider to use MOnClickAsync instead<br />
	* **click** : () -> void<br />

