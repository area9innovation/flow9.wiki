## Flow Wiki<br />

### **Transform**<br />

Do not construct FSelect and friends directly - use the functions above instead.<br />
* **ConstBehaviour**<br />
	* **constv** : ?<br />

* **DynamicBehaviour**<br />
	The runtime representation of a behaviour<br />
	* **value** : ref ?<br />
	* **subscribers** : DList\<(?) -> void\><br />

* **FSelect**<br />

* **FSelect2**<br />

* **FSubSelect**<br />

* **[Behaviour](Behaviour)**<br />
	* **ConstBehaviour**<br />
		* **constv** : ?<br />

	* **DynamicBehaviour**<br />
		The runtime representation of a behaviour<br />
		* **value** : ref ?<br />
		* **subscribers** : DList\<(?) -> void\><br />


* **FConstructable**<br />

* **fselect** -> [Transform](Transform)<br />
	Example: fselect(b, FLift(\bv -> whatever));<br />
	fselect and friends are distinct for output value.<br />
	* **b** : [Transform](Transform)\<??\><br />
	* **fn** : [FFn](FFn)\<??, ?\><br />

* **fselect2** -> [Transform](Transform)<br />
	* **b1** : [Transform](Transform)\<??\><br />
	* **b2** : [Transform](Transform)\<???\><br />
	* **fn** : [FFn2](FFn2)\<??, ???, ?\><br />

* **fselect3** -> [Transform](Transform)<br />
	* **v1** : [Transform](Transform)\<??\><br />
	* **v2** : [Transform](Transform)\<???\><br />
	* **v3** : [Transform](Transform)\<????\><br />
	* **fn** : (??, ???, ????) -> ?<br />

* **fselect4** -> [Transform](Transform)<br />
	* **v1** : [Transform](Transform)\<??\><br />
	* **v2** : [Transform](Transform)\<???\><br />
	* **v3** : [Transform](Transform)\<????\><br />
	* **v4** : [Transform](Transform)\<?????\><br />
	* **fn** : (??, ???, ????, ?????) -> ?<br />

* **fselect5** -> [Transform](Transform)<br />
	* **v1** : [Transform](Transform)\<??\><br />
	* **v2** : [Transform](Transform)\<???\><br />
	* **v3** : [Transform](Transform)\<????\><br />
	* **v4** : [Transform](Transform)\<?????\><br />
	* **v5** : [Transform](Transform)\<??????\><br />
	* **fn** : (??, ???, ????, ?????, ??????) -> ?<br />

* **fselect6** -> [Transform](Transform)<br />
	* **v1** : [Transform](Transform)\<??\><br />
	* **v2** : [Transform](Transform)\<???\><br />
	* **v3** : [Transform](Transform)\<????\><br />
	* **v4** : [Transform](Transform)\<?????\><br />
	* **v5** : [Transform](Transform)\<??????\><br />
	* **v6** : [Transform](Transform)\<???????\><br />
	* **fn** : (??, ???, ????, ?????, ??????, ???????) -> ?<br />

* **fselect7** -> [Transform](Transform)<br />
	* **v1** : [Transform](Transform)\<??\><br />
	* **v2** : [Transform](Transform)\<???\><br />
	* **v3** : [Transform](Transform)\<????\><br />
	* **v4** : [Transform](Transform)\<?????\><br />
	* **v5** : [Transform](Transform)\<??????\><br />
	* **v6** : [Transform](Transform)\<???????\><br />
	* **v7** : [Transform](Transform)\<????????\><br />
	* **fn** : (??, ???, ????, ?????, ??????, ???????, ????????) -> ?<br />

* **fselect8** -> [Transform](Transform)<br />
	* **v1** : [Transform](Transform)\<??\><br />
	* **v2** : [Transform](Transform)\<???\><br />
	* **v3** : [Transform](Transform)\<????\><br />
	* **v4** : [Transform](Transform)\<?????\><br />
	* **v5** : [Transform](Transform)\<??????\><br />
	* **v6** : [Transform](Transform)\<???????\><br />
	* **v7** : [Transform](Transform)\<????????\><br />
	* **v8** : [Transform](Transform)\<?????????\><br />
	* **fn** : (??, ???, ????, ?????, ??????, ???????, ????????, ?????????) -> ?<br />

* **fselect9** -> [Transform](Transform)<br />
	* **v1** : [Transform](Transform)\<??\><br />
	* **v2** : [Transform](Transform)\<???\><br />
	* **v3** : [Transform](Transform)\<????\><br />
	* **v4** : [Transform](Transform)\<?????\><br />
	* **v5** : [Transform](Transform)\<??????\><br />
	* **v6** : [Transform](Transform)\<???????\><br />
	* **v7** : [Transform](Transform)\<????????\><br />
	* **v8** : [Transform](Transform)\<?????????\><br />
	* **v9** : [Transform](Transform)\<??????????\><br />
	* **fn** : (??, ???, ????, ?????, ??????, ???????, ????????, ?????????, ??????????) -> ?<br />

* **fsubselect** -> [Transform](Transform)<br />
	* **b** : [Transform](Transform)\<??\><br />
	* **fn** : [FFn](FFn)\<??, [Transform](Transform)\<?\>\><br />

* **fsubselect2** -> [Transform](Transform)<br />
	* **b1** : [Transform](Transform)\<??\><br />
	* **b2** : [Transform](Transform)\<???\><br />
	* **fn** : (??, ???) -> [Transform](Transform)\<?\><br />

* **fdisposable** -> [Transform](Transform)<br />
	disposer is called after last unsubcription from b Transform<br />
	* **b** : [Transform](Transform)\<?\><br />
	* **disposer** : () -> void<br />

* **fconstructable** -> [Transform](Transform)<br />
	* **b** : [Transform](Transform)\<?\><br />
	* **constructor** : () -> () -> void<br />

* **faddition** -> [Transform](Transform)<br />
	Common functions. Use FLift for other functions<br />
	* **b1** : [Transform](Transform)\<double\><br />
	* **b2** : [Transform](Transform)\<double\><br />

* **fsubtract** -> [Transform](Transform)<br />
	* **b1** : [Transform](Transform)\<double\><br />
	* **b2** : [Transform](Transform)\<double\><br />

* **fmultiply** -> [Transform](Transform)<br />
	* **b1** : [Transform](Transform)\<double\><br />
	* **b2** : [Transform](Transform)\<double\><br />

* **fadditioni** -> [Transform](Transform)<br />
	* **b1** : [Transform](Transform)\<int\><br />
	* **b2** : [Transform](Transform)\<int\><br />

* **fsubtracti** -> [Transform](Transform)<br />
	* **b1** : [Transform](Transform)\<int\><br />
	* **b2** : [Transform](Transform)\<int\><br />

* **fmultiplyi** -> [Transform](Transform)<br />
	* **b1** : [Transform](Transform)\<int\><br />
	* **b2** : [Transform](Transform)\<int\><br />

* **fgreater** -> [Transform](Transform)<br />
	* **b1** : [Transform](Transform)\<double\><br />
	* **b2** : [Transform](Transform)\<double\><br />

* **fless** -> [Transform](Transform)<br />
	* **b1** : [Transform](Transform)\<double\><br />
	* **b2** : [Transform](Transform)\<double\><br />

* **fgreateri** -> [Transform](Transform)<br />
	* **b1** : [Transform](Transform)\<int\><br />
	* **b2** : [Transform](Transform)\<int\><br />

* **flessi** -> [Transform](Transform)<br />
	* **b1** : [Transform](Transform)\<int\><br />
	* **b2** : [Transform](Transform)\<int\><br />

* **fdivide** -> [Transform](Transform)<br />
	If b2 is 0, then the result is 0<br />
	* **b1** : [Transform](Transform)\<double\><br />
	* **b2** : [Transform](Transform)\<double\><br />

* **fnegate** -> [Transform](Transform)<br />
	* **b1** : [Transform](Transform)\<double\><br />

* **fdividei** -> [Transform](Transform)<br />
	* **b1** : [Transform](Transform)\<int\><br />
	* **b2** : [Transform](Transform)\<int\><br />

* **fnegatei** -> [Transform](Transform)<br />
	* **b1** : [Transform](Transform)\<int\><br />

* **fmax** -> [Transform](Transform)<br />
	* **b1** : [Transform](Transform)\<?\><br />
	* **b2** : [Transform](Transform)\<?\><br />

* **fmin** -> [Transform](Transform)<br />
	For bools, this is OR<br />
	* **b1** : [Transform](Transform)\<?\><br />
	* **b2** : [Transform](Transform)\<?\><br />

* **fmax3** -> [Transform](Transform)<br />
	For bools, this is AND<br />
	* **b1** : [Transform](Transform)\<?\><br />
	* **b2** : [Transform](Transform)\<?\><br />
	* **b3** : [Transform](Transform)\<?\><br />

* **fmin3** -> [Transform](Transform)<br />
	For bools, this is OR<br />
	* **b1** : [Transform](Transform)\<?\><br />
	* **b2** : [Transform](Transform)\<?\><br />
	* **b3** : [Transform](Transform)\<?\><br />

* **fmaxA** -> [Transform](Transform)<br />
	For bools, this is AND<br />
	* **v** : \[ [Transform](Transform)\<?\> \]<br />
	* **def** : ?<br />

* **fminA** -> [Transform](Transform)<br />
	* **v** : \[ [Transform](Transform)\<?\> \]<br />
	* **def** : ?<br />

* **farray** -> [Transform](Transform)<br />
	* **v1** : [Transform](Transform)\<?\><br />

* **fconcat** -> [Transform](Transform)<br />
	* **v1** : [Transform](Transform)\<\[ ? \]\><br />
	* **v2** : [Transform](Transform)\<\[ ? \]\><br />

* **farrayPush** -> [Transform](Transform)<br />
	* **v1** : [Transform](Transform)\<\[ ? \]\><br />
	* **v2** : [Transform](Transform)\<?\><br />

* **fconcatA** -> [Transform](Transform)<br />
	* **v** : [Transform](Transform)\<\[\[ ? \]\]\><br />

* **fcontains** -> [Transform](Transform)<br />
	* **v1** : [Transform](Transform)\<\[ ? \]\><br />
	* **v2** : [Transform](Transform)\<?\><br />

* **fif** -> [Transform](Transform)<br />
	* **b1** : [Transform](Transform)\<bool\><br />
	* **then1** : [Transform](Transform)\<?\><br />
	* **else1** : [Transform](Transform)\<?\><br />

* **feq** -> [Transform](Transform)<br />
	* **b** : [Transform](Transform)\<?\><br />
	* **v** : ?<br />

* **fneq** -> [Transform](Transform)<br />
	* **a** : [Transform](Transform)\<?\><br />
	* **v** : ?<br />

* **fequal** -> [Transform](Transform)<br />
	* **a** : [Transform](Transform)\<?\><br />
	* **b** : [Transform](Transform)\<?\><br />

* **fnotequal** -> [Transform](Transform)<br />
	* **a** : [Transform](Transform)\<?\><br />
	* **b** : [Transform](Transform)\<?\><br />

* **fnot** -> [Transform](Transform)<br />
	* **b** : [Transform](Transform)\<bool\><br />

* **fand** -> [Transform](Transform)<br />
	* **a** : [Transform](Transform)\<bool\><br />
	* **b** : [Transform](Transform)\<bool\><br />

* **fOr** -> [Transform](Transform)<br />
	* **a** : [Transform](Transform)\<bool\><br />
	* **b** : [Transform](Transform)\<bool\><br />

* **fxor** -> [Transform](Transform)<br />
	* **a** : [Transform](Transform)\<bool\><br />
	* **b** : [Transform](Transform)\<bool\><br />

* **fpair** -> [Transform](Transform)<br />
	* **v1** : [Transform](Transform)\<?\><br />
	* **v2** : [Transform](Transform)\<??\><br />

* **fwidthheight** -> [Transform](Transform)<br />
	ftriple -> see fusion_utils.flow<br />
	fquadruple -> see fusion_utils.flow<br />
	* **wd** : [Transform](Transform)\<double\><br />
	* **hgt** : [Transform](Transform)\<double\><br />

* **fwh** -> [Transform](Transform)<br />
	* **wd** : [Transform](Transform)\<double\><br />
	* **hgt** : [Transform](Transform)\<double\><br />

* **fpoint** -> [Transform](Transform)<br />
	* **x** : [Transform](Transform)\<double\><br />
	* **y** : [Transform](Transform)\<double\><br />

* **fpointX** -> [Transform](Transform)<br />
	* **point** : [Transform](Transform)\<Point\><br />

* **fpointY** -> [Transform](Transform)<br />
	* **point** : [Transform](Transform)\<Point\><br />

* **ffactor** -> [Transform](Transform)<br />
	* **x** : [Transform](Transform)\<double\><br />
	* **y** : [Transform](Transform)\<double\><br />

* **ffactor2** -> [Transform](Transform)<br />
	* **f** : [Transform](Transform)\<double\><br />

* **ffactorX** -> [Transform](Transform)<br />
	* **factor** : [Transform](Transform)\<Factor\><br />

* **ffactorY** -> [Transform](Transform)<br />
	* **factor** : [Transform](Transform)\<Factor\><br />

* **fwidth** -> [Transform](Transform)<br />
	* **wh** : [Transform](Transform)\<WidthHeight\><br />

* **fheight** -> [Transform](Transform)<br />
	* **wh** : [Transform](Transform)\<WidthHeight\><br />

* **fmerge** -> [Transform](Transform)<br />
	* **v** : \[ [Transform](Transform)\<?\> \]<br />

* **fmergeTree** -> [Transform](Transform)<br />
	* **v** : Tree\<??, [Transform](Transform)\<?\>\><br />

* **fsum** -> [Transform](Transform)<br />
	* **v** : \[ [Transform](Transform)\<double\> \]<br />

* **fsumi** -> [Transform](Transform)<br />
	* **v** : \[ [Transform](Transform)\<int\> \]<br />

* **faverage** -> [Transform](Transform)<br />
	* **a** : \[ [Transform](Transform)\<double\> \]<br />

* **ftransistor** -> [Transform](Transform)<br />
	* **g** : [Transform](Transform)\<bool\><br />
	* **v** : [Transform](Transform)\<?\><br />

* **fthrottle** -> [Transform](Transform)<br />
	* **v** : [Transform](Transform)\<?\><br />
	* **samplingRate** : int<br />

* **fthrottle2** -> [Transform](Transform)<br />
	* **v** : [Transform](Transform)\<?\><br />
	* **maxDelta** : int<br />

* **fthrottleNextFrame** -> [Transform](Transform)<br />
	* **v** : [Transform](Transform)\<?\><br />

* **fthrottle2NextFrame** -> [Transform](Transform)<br />
	* **v** : [Transform](Transform)\<?\><br />

* **fselectWithLast** -> [Transform](Transform)<br />
	* **b** : [Transform](Transform)\<??\><br />
	* **fn** : [FFn2](FFn2)\<??, ??, ?\><br />

* **fdelay** -> [Transform](Transform)<br />
	* **v** : [Transform](Transform)\<?\><br />
	* **ms** : int<br />

* **fstall** -> [Transform](Transform)<br />
	* **v** : [Transform](Transform)\<?\><br />
	* **ms** : int<br />

