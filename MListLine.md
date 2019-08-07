## Flow Wiki<br />

### **MListLine**<br />


* **MSingleLine**<br />

	* **title** - string <br />
	* **state** - \[[MListLineState](MListLineState)\] <br />


* **MDoubleLine**<br />

	* **title** - string <br />
	* **subtitle** - string <br />
	* **state** - \[[MListLineState](MListLineState)\] <br />


* **MTripleLine**<br />

	* **title** - string <br />
	* **subtitle** - string <br />
	* **state** - \[[MListLineState](MListLineState)\] <br />


* **MSubmenuLine**<br />

	* **main** - [MListLine](MListLine) <br />
	* **lines** - [Transform](Transform)\<\[[MListLine](MListLine)\]\> <br />
	* **style** - \[[MSubListStyle](MSubListStyle)\] <br />
	* **expanded** - DynamicBehaviour\<bool\> <br />


* **MCustomLine**<br />

	* **content** - [Material](Material) <br />
	* **state** - \[[MListLineState](MListLineState)\] <br />


* **MSeparatorLine**<br />



