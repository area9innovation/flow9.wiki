## Flow Wiki<br />

### **MFixedRowStyle**<br />


* **[TGraphicsStyle](TGraphicsStyle)**<br />

* **MOnClick**<br />
	Only one type of MOnClick* is called when several conflicting styles are used.<br />
	For example if button has MOnClick and MOnTripleClick, only MOnTripleClick on triple click.<br />
	If click starts some async task, then consider to use MOnClickAsync instead<br />

	* **click** - () -> void <br />


