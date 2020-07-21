## Flow Wiki<br />

### **MaterialFocus**<br />

* **MFocusGroup**<br />
	* **isInitialized** : DynamicBehaviour\<bool\><br />
	* **managerId** : int<br />
	* **id** : [Transform](Transform)\<int\><br />
	* **form** : [FForm](FForm)<br />
	* **tabOrder** : [Transform](Transform)\<\[ int \]\><br />
	* **zorder** : [Transform](Transform)\<int\><br />
	* **iScriptId** : Maybe\<string\><br />
	* **name** : string<br />
	* **parent** : Maybe\<MFocusGroup\><br />
	* **vertical** : Maybe\<MFocusGroup\><br />
	* **horizontal** : Maybe\<MFocusGroup\><br />
	* **focusedId** : DynamicBehaviour\<int\><br />
	* **nextId** : DynamicBehaviour\<int\><br />
	* **previousFocusedId** : int<br />
	* **focusIds** : DynamicBehaviour\<Tree\<int, [MaterialFocus](MaterialFocus)\>\><br />
	* **nextFocusId** : int<br />
	* **iScriptIds** : DynamicBehaviour\<Tree\<string, [MaterialFocus](MaterialFocus)\>\><br />
	* **enabled** : [Transform](Transform)\<bool\><br />
	* **zorderEnabled** : [Transform](Transform)\<bool\><br />
	* **keysEnabled** : [Transform](Transform)\<bool\><br />
	* **focusEnabled** : [Transform](Transform)\<bool\><br />
	* **hintMarkerEnabled** : [Transform](Transform)\<bool\><br />
	* **recordingEnabled** : [Transform](Transform)\<bool\><br />
	* **selectionEnabled** : [Transform](Transform)\<bool\><br />
	* **focused** : DynamicBehaviour\<bool\><br />
	* **active** : DynamicBehaviour\<bool\><br />
	* **transformMatrix** : [Transform](Transform)\<TransformMatrix\><br />
	* **widthHeight** : [Transform](Transform)\<WidthHeight\><br />
	* **scrollInfo** : Maybe\<MScrollInfo\><br />
	* **rtl** : bool<br />
	* **theme** : MaterialTheme<br />
	* **behaviours** : Tree\<string, Pair\<DynamicBehaviour\<flow\>, [IScriptRecordType](IScriptRecordType)\>\><br />

* **MFocus**<br />
	* **id** : [Transform](Transform)\<int\><br />
	* **form** : [FForm](FForm)<br />
	* **tabOrder** : [Transform](Transform)\<\[ int \]\><br />
	* **iScriptId** : Maybe\<string\><br />
	* **name** : string<br />
	* **title** : [Transform](Transform)\<string\><br />
	* **parent** : MFocusGroup<br />
	* **onClick** : Maybe\<() -> void\><br />
	* **down** : DynamicBehaviour\<bool\><br />
	* **rightDown** : DynamicBehaviour\<bool\><br />
	* **middleDown** : DynamicBehaviour\<bool\><br />
	* **hover** : DynamicBehaviour\<bool\><br />
	* **enabled** : [Transform](Transform)\<bool\><br />
	* **focusEnabled** : [Transform](Transform)\<bool\><br />
	* **recordingEnabled** : [Transform](Transform)\<bool\><br />
	* **focused** : DynamicBehaviour\<bool\><br />
	* **active** : DynamicBehaviour\<bool\><br />
	* **selected** : DynamicBehaviour\<bool\><br />
	* **transformMatrix** : [Transform](Transform)\<TransformMatrix\><br />
	* **widthHeight** : [Transform](Transform)\<WidthHeight\><br />
	* **updateEnabled** : DynamicBehaviour\<bool\><br />
	* **behaviours** : Tree\<string, Pair\<DynamicBehaviour\<flow\>, [IScriptRecordType](IScriptRecordType)\>\><br />

