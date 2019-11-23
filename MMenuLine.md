## Flow Wiki<br />

### **MMenuLine**<br />

* **[MDropDownMenuLine](MDropDownMenuLine)**<br />
	* **MMenuSingleLine**<br />
		* **title** : string<br />
		* **style** : \[ [MListLineState](MListLineState) \]<br />

	* **MMenuCustomLine**<br />
		* **content** : [Material](Material)<br />
		* **style** : \[ [MListLineState](MListLineState) \]<br />

	* **MSeparatorLine**<br />

	* **MMenuGroupLine**<br />
		* **title** : string<br />
		* **style** : \[ [MListLineState](MListLineState) \]<br />


* **MSubMenu**<br />
	* **title** : string<br />
	* **items** : \[ [MMenuLine](MMenuLine) \]<br />
	* **style** : \[ [MSubMenuStyle](MSubMenuStyle) \]<br />

* **MSubMenuDynamic**<br />
	* **title** : [Transform](Transform)\<string\><br />
	* **items** : [Transform](Transform)\<\[ [MMenuLine](MMenuLine) \]\><br />
	* **style** : \[ [MSubMenuStyle](MSubMenuStyle) \]<br />

