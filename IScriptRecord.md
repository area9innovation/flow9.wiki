## Flow Wiki<br />

### **IScriptRecord**<br />

* **IScriptRequestRecord**<br />
	* **url** : string<br />
	* **post** : bool<br />
	* **headers** : \[ KeyValue \]<br />
	* **params** : \[ KeyValue \]<br />
	* **delay** : double<br />
	* **response** : [IScriptRequestRespose](IScriptRequestRespose)<br />

* **IScriptScreenshot**<br />
	* **behaviours** : Tree\<Pair\<\[ int \], string\>, Tree\<string, flow\>\><br />
	* **check** : bool<br />

* **IScriptLogicalScreenshot**<br />
	* **screenshot** : string<br />
	* **size** : WidthHeight<br />

* **IScriptVisualScreenshot**<br />
	* **screenshot** : string<br />

* **IScriptCheck**<br />
	* **behaviourDescriptor** : IScriptBehaviourDescriptor<br />
	* **checkFn** : (flow) -> bool<br />
	* **type** : [IScriptRecordType](IScriptRecordType)<br />

* **IScriptNested**<br />
	* **componentName** : string<br />
	* **id** : List\<[IScriptIdentifier](IScriptIdentifier)\><br />
	* **iScript** : IScript<br />

* **IScript**<br />
	recordingStarted - is a timestamp of the moment when recording started<br />
	stack is a list of actions performed in order<br />
	* **recordingStarted** : double<br />
	* **stack** : Tree\<double, \[ [IScriptRecord](IScriptRecord) \]\><br />

* **[IScriptEditableRecord](IScriptEditableRecord)**<br />
	* **IScriptBehaviourRecord**<br />
		* **descriptor** : IScriptBehaviourDescriptor<br />
		* **value** : flow<br />
		* **type** : [IScriptRecordType](IScriptRecordType)<br />
		* **callstack** : string<br />

	* **IScriptInputRecord**<br />
		* **behaviourDescriptor** : IScriptBehaviourDescriptor<br />
		* **name** : string<br />
		* **possibleValues** : \[ flow \]<br />
		* **valueTypeHelper** : string<br />

	* **IScriptOutputRecord**<br />
		* **behaviourDescriptor** : IScriptBehaviourDescriptor<br />
		* **name** : string<br />

	* **IScriptStageWidthHeight**<br />
		* **wh** : WidthHeight<br />


* **IScriptUrlRecord**<br />
	* **url** : string<br />

* **[IScriptGeneratedRecord](IScriptGeneratedRecord)**<br />
	* **[IScriptGeneratedRecordCommand](IScriptGeneratedRecordCommand)**<br />
		* **IScriptSearchBehaviourRecord**<br />
			* **descriptor** : IScriptBehaviourDescriptor<br />
			* **value** : flow<br />

		* **IScriptSearchText**<br />
			* **text** : string<br />
			* **id** : List\<[IScriptIdentifier](IScriptIdentifier)\><br />

		* **IScriptCountChildren**<br />
			* **target** : List\<[IScriptIdentifier](IScriptIdentifier)\><br />
			* **num** : int<br />


	* **IScriptGeneratedStart**<br />
		* **start** : IScriptSearchText<br />
		* **command** : [IScriptGeneratedRecordCommand](IScriptGeneratedRecordCommand)<br />


