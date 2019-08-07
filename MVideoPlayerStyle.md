## Flow Wiki<br />

### **MVideoPlayerStyle**<br />

Ignores OnVideoLoadingError and FVideoControls<br />

* **[FVideoStyle](FVideoStyle)**<br />

* **[MColor](MColor)**<br />
	https://www.google.com/design/spec/style/color.html#color-color-palette<br />
	To construct a color, use one of the functions below<br />

	* **color** - [MColorName](MColorName) <br />
	* **shade** - int <br />
	* **accent** - bool <br />


* **MEnabled**<br />
	Disables inner clickable materials in most of the components<br />

	* **enabled** - [Transform](Transform)\<bool\> <br />


* **MPlayerShowPanel**<br />

	* **show** - [Transform](Transform)\<bool\> <br />


* **MPlayerPanelAutoHide**<br />



* **MPlayerControls**<br />
	Hides panel 1 sec after playing was started, returns it on pause.<br />

	* **controls** - \[[MPlayerControl](MPlayerControl)\] <br />


* **MPlayerVisibleRange**<br />
	video range displayed in UI<br />

	* **start** - [Transform](Transform)\<double\> <br />
	* **end** - [Transform](Transform)\<double\> <br />


