## Material Wiki<br />

### **MColumnStyle**<br />


* **RightAlign**<br />

* **CenterAlign**<br />

* **MSort**<br />
	Style for custom sorting<br />

	* **colCompares** - (int, int) -> int <br />


* **MAutoSort**<br />
	Auto sorting algorithm, works fine with most cases, MSort is needed only in special ones<br />



* **MMaxWidth**<br />
	Max width of the column, should be used with MFullWidth or MFullAdvanced. If less than column width, the latter wins.<br />

	* **width** - int <br />


* **MWidthByContent**<br />
	Sets column width by content width. Overrides "width" parameter and MMaxWidth.<br />



