## Flow Wiki<br />

### **MTreeEditor**<br />

* **state** : MTreeEditorState\<?, ??\><br />
* **tree** : DynamicBehaviour\<\[ MTreeEditorNode\<?, ??\> \]\><br />
* **toolbar** : [MMenuPanel](MMenuPanel)<br />
* **view** : [Material](Material)<br />

* **makeMTreeEditor** -> [MTreeEditor](MTreeEditor)<br />
	Creates tree node string editor (add, delete, move, edit) with keyboard support<br />
	and customizable with additional data and controls<br />
	Check MTreeStyle in material.flow for more styles<br />
	* **manager** : MaterialManager<br />
	* **tree** : DynamicBehaviour\<\[ MTreeEditorNode\<?, ??\> \]\><br />
	* **getNewNode** : (**cb** : (MTreeEditorNode\<?, ??\>) -> void) -> void<br />
	* **style** : \[ [MTreeEditorStyle](MTreeEditorStyle)\<?, ??\> \]<br />

