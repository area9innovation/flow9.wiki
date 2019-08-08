## Flow Wiki<br />

### **IScriptState**<br />

Current IScript recording and replaying state<br />
* **IScriptRecording**<br />
	* **captureOptions** : CaptureOptions<br />
	* **continueRecording** : bool<br />

* **IScriptRecordingPaused**<br />
	* **captureOptions** : CaptureOptions<br />
	* **continueRecording** : bool<br />

* **IScriptReplaying**<br />
	* **onFinish** : (**result** : \[ IScriptReplayResult \]) -> void<br />

* **IScriptReplayingPaused**<br />

* **IScriptScenarioReplaying**<br />
	* **onFinish** : (**result** : \[ IScriptReplayResult \]) -> void<br />

* **IScriptScenarioReplayingPaused**<br />

* **IScriptStopped**<br />

* **[IScriptAddRecord](IScriptAddRecord)**<br />
	* **IScriptAddMFocusRecord**<br />
		* **addDialog** : (**focus** : MFocus) -> void<br />

	* **IScriptAddMFocusGroupRecord**<br />
		* **addDialog** : (**focus** : MFocusGroup) -> void<br />

	* **IScriptAddMFocusAlias**<br />
		* **addDialog** : (**focus** : MFocus) -> void<br />

	* **IScriptAddMFocusGroupAlias**<br />
		* **addDialog** : (**focus** : MFocusGroup) -> void<br />


