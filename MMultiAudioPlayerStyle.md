## Flow Wiki<br />

### **MMultiAudioPlayerStyle**<br />

* **[FVideoStyle](FVideoStyle)**<br />
	* **FVideoKeepAspectRatio**<br />
		If true fits in wh with correct aspect ratio<br />
		* **keep** : [Transform](Transform)\<bool\><br />

	* **FVideoPlay**<br />
		FVideoPlay and FVideoPosition can be changed outside and also are updated from player<br />
		play is changed to false at the end of a video if loop is false<br />
		* **play** : DynamicBehaviour\<bool\><br />

	* **FVideoPosition**<br />
		* **position** : DynamicBehaviour\<double\><br />

	* **FVideoLength**<br />
		* **length** : DynamicBehaviour\<double\><br />

	* **FVideoVolume**<br />
		volume is 1.0 by default<br />
		* **volume** : DynamicBehaviour\<double\><br />

	* **FVideoFullscreen**<br />
		* **fullscreen** : DynamicBehaviour\<bool\><br />

	* **FVideoLoop**<br />
		loop is false by default<br />
		* **loop** : [Transform](Transform)\<bool\><br />

	* **FVideoControls**<br />
		* **controls** : \[ PlayerControl \]<br />

	* **FVideoSubtitles**<br />
		* **subtitles** : [Transform](Transform)\<VideoSubtitle\><br />

	* **FVideoTimeRange**<br />
		start, end are in seconds<br />
		* **start** : [Transform](Transform)\<double\><br />
		* **end** : [Transform](Transform)\<double\><br />

	* **FVideoPlaybackRate**<br />
		* **rate** : DynamicBehaviour\<double\><br />

	* **FVideoRealSize**<br />
		* **size** : DynamicBehaviour\<WidthHeight\><br />

	* **FVideoGetCurrentFrame**<br />
		get current frame as base64 string<br />
		* **fn** : ref () -> string<br />

* **SynchroCalls**<br />

* **StreamStatus**<br />

* **OnVideoLoadingError**<br />

* **ViewBounds**<br />

* **MediaStream**<br />

	* **FVideoAdditionalSources**<br />
		Additional video stream urls<br />
		Allows to specify different video formats<br />
		* **sources** : \[ FVideoSource \]<br />


* **IndexInPlaylist**<br />
	to switch files (samples) in multiplayer<br />
	* **index** : DynamicBehaviour\<int\><br />

