## Flow Wiki<br />

### **MAudioPlayerStyle**<br />

* **[MVideoPlayerStyle](MVideoPlayerStyle)**<br />
	Ignores OnVideoLoadingError and FVideoControls<br />
	* **[FVideoStyle](FVideoStyle)**<br />
		* **FVideoKeepAspectRatio**<br />
			If true fits in wh with correct aspect ratio<br />
			* **keep** : [Transform](Transform)\<bool\><br />

		* **FVideoCoverBox**<br />
			If true, fills the box, keeping aspect ratio. In case of video and box aspect ratios are not equal, video will be cropped.<br />
			* **cover** : [Transform](Transform)\<bool\><br />
			* **style** : \[ [FVideoCoverBoxStyle](FVideoCoverBoxStyle) \]<br />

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

		* **FVideoSubtitlesAlignBottom**<br />

		* **FVideoSubtitlesBottomBorder**<br />
			* **border** : double<br />

		* **FVideoSubtitlesScaleMode**<br />
			Subtitles are scaling with video. -1. is for no limit<br />
			* **min** : double<br />
			* **max** : double<br />

		* **FVideoTimeRange**<br />
			start, end are in seconds<br />
			* **start** : [Transform](Transform)\<double\><br />
			* **end** : [Transform](Transform)\<double\><br />

		* **FVideoPlaybackRate**<br />
			* **rate** : DynamicBehaviour\<double\><br />

		* **FVideoRealSize**<br />
			* **size** : DynamicBehaviour\<WidthHeight\><br />

		* **FInspectVideoArea**<br />
			Inspects metrics of video clip itself<br />
			* **metrics** : DynamicBehaviour\<FVideoAreaMetrics\><br />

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


	* **[MThemeColor](MThemeColor)**<br />
		* **[MColor](MColor)**<br />
			https://www.google.com/design/spec/style/color.html#color-color-palette<br />
			To construct a color, use one of the functions below<br />
			* **color** : [MColorName](MColorName)<br />
			* **shade** : int<br />
			* **accent** : bool<br />

		* **MPrimaryColor**<br />

		* **MPrimaryVariantColor**<br />

		* **MSecondaryColor**<br />

		* **MSecondaryVariantColor**<br />

		* **MBackgroundColor**<br />

		* **MSurfaceColor**<br />

		* **MToolbarColor**<br />

		* **MErrorColor**<br />

		* **MOnPrimaryColor**<br />

		* **MOnSecondaryColor**<br />

		* **MOnBackgroundColor**<br />

		* **MOnSurfaceColor**<br />

		* **MOnToolbarColor**<br />

		* **MOnErrorColor**<br />

		* **MContrastingTextColor**<br />
			* **background** : [MThemeColor](MThemeColor)<br />

		* **MThemedColor**<br />
			* **light** : [MColor](MColor)<br />
			* **dark** : [MColor](MColor)<br />


	* **MPlayerBackground**<br />
		* **color** : [MThemeColor](MThemeColor)<br />

	* **MEnabled**<br />
		Disables inner clickable materials in most of the components<br />
		* **enabled** : [Transform](Transform)\<bool\><br />

	* **MPlayerShowPanel**<br />
		* **show** : [Transform](Transform)\<bool\><br />

	* **MPlayerPanelAutoHide**<br />

	* **MPlayerControls**<br />
		* **controls** : \[ [MPlayerControl](MPlayerControl) \]<br />

	* **MPlayerVisibleRange**<br />
		video range displayed in UI<br />
		* **start** : [Transform](Transform)\<double\><br />
		* **end** : [Transform](Transform)\<double\><br />

	* **MAnimatedSubtitles**<br />
		* **subtitles** : [Transform](Transform)\<VideoSubtitle\><br />
		* **style** : \[ [MAnimatedSubtitleStyle](MAnimatedSubtitleStyle) \]<br />

	* **MPlayerDisableKeyboardShortcuts**<br />
		Hides panel 1 sec after playing was started, returns it on pause.<br />


* **MWidth**<br />
	* **width** : double<br />

