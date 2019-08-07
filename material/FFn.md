## Flow Wiki<br />

### **FFn**<br />

Builtin functions - use the functions above instead<br />

* **FLift**<br />
	This is for using any other transform function<br />

	* **fn** - (typevariable ?) -> typevariable ?? <br />


* **FCompose**<br />
	f1 o f2 == f1(f2(x))<br />

	* **f1** - [FFn](FFn)\<flow, typevariable ??\> <br />
	* **f2** - [FFn](FFn)\<typevariable ?, flow\> <br />


* **FIdentity**<br />
	Trivial function<br />



* **FNegate**<br />



* **FAddConst**<br />

	* **c** - double <br />


* **FMulConst**<br />

	* **c** - double <br />


* **FMaxConst**<br />

	* **c** - typevariable ? <br />


* **FMinConst**<br />

	* **c** - typevariable ? <br />


* **FEqual**<br />

	* **v** - typevariable ? <br />


* **FIf**<br />

	* **then** - typevariable ? <br />
	* **else_** - typevariable ? <br />


