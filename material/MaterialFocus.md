## Material Wiki<br />

### **MaterialFocus**<br />


* **MFocusGroup**<br />

	* **managerId** - int <br />
	* **id** - Transform\<int\> <br />
	* **form** - FForm <br />
	* **tabOrder** - Transform\<\[int\]\> <br />
	* **zorder** - Transform\<int\> <br />
	* **iScriptId** - Maybe\<string\> <br />
	* **name** - string <br />
	* **parent** - Maybe\<MFocusGroup\> <br />
	* **vertical** - Maybe\<MFocusGroup\> <br />
	* **horizontal** - Maybe\<MFocusGroup\> <br />
	* **focusedId** - DynamicBehaviour\<int\> <br />
	* **nextId** - DynamicBehaviour\<int\> <br />
	* **previousFocusedId** - int <br />
	* **focusIds** - DynamicBehaviour\<Tree\<int, [MaterialFocus](MaterialFocus)\>\> <br />
	* **iScriptIds** - DynamicBehaviour\<Tree\<string, [MaterialFocus](MaterialFocus)\>\> <br />
	* **enabled** - Transform\<bool\> <br />
	* **zorderEnabled** - Transform\<bool\> <br />
	* **focusEnabled** - Transform\<bool\> <br />
	* **recordingEnabled** - Transform\<bool\> <br />
	* **selectionEnabled** - Transform\<bool\> <br />
	* **focused** - DynamicBehaviour\<bool\> <br />
	* **active** - DynamicBehaviour\<bool\> <br />
	* **position** - Transform\<PositionScale\> <br />
	* **widthHeight** - Transform\<WidthHeight\> <br />
	* **theme** - MaterialTheme <br />
	* **behaviours** - Tree\<string, Pair\<DynamicBehaviour\<flow\>, [IScriptRecordType](IScriptRecordType)\>\> <br />


* **MFocus**<br />

	* **id** - Transform\<int\> <br />
	* **form** - FForm <br />
	* **tabOrder** - Transform\<\[int\]\> <br />
	* **iScriptId** - Maybe\<string\> <br />
	* **name** - string <br />
	* **title** - Transform\<string\> <br />
	* **parent** - MFocusGroup <br />
	* **onClick** - Maybe\<() -> void\> <br />
	* **down** - DynamicBehaviour\<bool\> <br />
	* **hover** - DynamicBehaviour\<bool\> <br />
	* **enabled** - Transform\<bool\> <br />
	* **focusEnabled** - Transform\<bool\> <br />
	* **recordingEnabled** - Transform\<bool\> <br />
	* **focused** - DynamicBehaviour\<bool\> <br />
	* **active** - DynamicBehaviour\<bool\> <br />
	* **selected** - DynamicBehaviour\<bool\> <br />
	* **position** - Transform\<PositionScale\> <br />
	* **widthHeight** - Transform\<WidthHeight\> <br />
	* **updateEnabled** - DynamicBehaviour\<bool\> <br />
	* **behaviours** - Tree\<string, Pair\<DynamicBehaviour\<flow\>, [IScriptRecordType](IScriptRecordType)\>\> <br />


