## Material Wiki<br />

### **MStepperStyle**<br />


* **MIconSize**<br />
	Width and height of the icon<br />
	24px by default<br />

	* **size** - double <br />


* **MWarningIconColor**<br />

	* **color** - [MColor](MColor) <br />


* **MActiveIconColor**<br />

	* **color** - [MColor](MColor) <br />


* **MInactiveIconColor**<br />

	* **color** - [MColor](MColor) <br />


* **MEditIconColor**<br />

	* **color** - [MColor](MColor) <br />


* **MCheckCircleIconColor**<br />

	* **color** - [MColor](MColor) <br />


* **MBackButton**<br />

	* **text** - string <br />
	* **style** - \[[MTextButtonStyle](MTextButtonStyle)\] <br />
	* **state** - \[[MButtonState](MButtonState)\] <br />


* **MContinueButton**<br />

	* **text** - string <br />
	* **style** - \[[MTextButtonStyle](MTextButtonStyle)\] <br />
	* **state** - \[[MButtonState](MButtonState)\] <br />


* **MCompleteButton**<br />

	* **text** - string <br />
	* **style** - \[[MTextButtonStyle](MTextButtonStyle)\] <br />
	* **state** - \[[MButtonState](MButtonState)\] <br />


* **MCancelButton**<br />

	* **text** - string <br />
	* **style** - \[[MTextButtonStyle](MTextButtonStyle)\] <br />
	* **state** - \[[MButtonState](MButtonState)\] <br />


* **MStepperAddScroll**<br />



* **MHideCancelButton**<br />



* **MSetIntervalBetweenTitles**<br />

	* **size** - double <br />


* **MUpdatingStepsNumLabels**<br />
	updating steps num labels on steps visibility changing<br />



* **MHideFirstStepOnStart**<br />
	allows to keep the first step collapsed on start and open it by clicking on title<br />



* **MHeaderTextStyles**<br />
	Font styles of title and subtitle (now used only font color and font size)<br />
	truncateText - truncate the long text (in title and subtitle) and add ellipsis at the end<br />
	also tooltips for truncated text will be added<br />

	* **titleStyle** - \[[MTextStyle](MTextStyle)\] <br />
	* **subtitleStyle** - \[[MTextStyle](MTextStyle)\] <br />
	* **truncateText** - bool <br />


* **MHStepperContentBorder**<br />

	* **left** - double <br />
	* **top** - double <br />
	* **right** - double <br />
	* **bottom** - double <br />


* **MHStepperFooterBorder**<br />

	* **left** - double <br />
	* **top** - double <br />
	* **right** - double <br />
	* **bottom** - double <br />


* **MStepperCustomFooter**<br />
	Allows to change the footer layout for hstepper<br />

	* **layout** - (**previous** - [Material](Material), **cancel** - [Material](Material), **next** - [Material](Material), **borders** - ([Material](Material)) -> [Material](Material)) -> [Material](Material) <br />


* **MStepperTestSupport**<br />

	* **support** - MWTestSupport <br />
	* **isTestPlaybackMode** - () -> bool <br />


* **MHStepperNoHeaderSeparators**<br />
	allows to remove upper and lower horizontal lines from the header<br />



