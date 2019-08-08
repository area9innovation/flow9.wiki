## Flow Wiki<br />

### **FFn**<br />

Builtin functions - use the functions above instead<br />
* **FLift**<br />
	This is for using any other transform function<br />
	* **fn** : (?) -> ??<br />

* **FCompose**<br />
	f1 o f2 == f1(f2(x))<br />
	* **f1** : [FFn](FFn)\<flow, ??\><br />
	* **f2** : [FFn](FFn)\<?, flow\><br />

* **FIdentity**<br />
	Trivial function<br />

* **FNegate**<br />

* **FAddConst**<br />
	* **c** : double<br />

* **FMulConst**<br />
	* **c** : double<br />

* **FMaxConst**<br />
	* **c** : ?<br />

* **FMinConst**<br />
	* **c** : ?<br />

* **FEqual**<br />
	* **v** : ?<br />

* **FIf**<br />
	* **then** : ?<br />
	* **else_** : ?<br />

* **fcompose** -> [FFn](FFn)<br />
	* **f1** : [FFn](FFn)\<flow, ??\><br />
	* **f2** : [FFn](FFn)\<?, flow\><br />

