## Flow Wiki<br />

### **MCopySize**<br />

Copies size of content to copyFn, copyFn result has no effect on overall metrics<br />
If above is true result of copyFn is placed on top of content<br />
Useful when you need to place TInteractive above or below another one<br />
* **content** : [Material](Material)<br />
* **copyFn** : ([Tropic](Tropic)) -> [Material](Material)<br />
* **above** : bool<br />

