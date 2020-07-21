## Flow Wiki<br />

### **TParagraphStyle**<br />

* **[FParagraphStyle](FParagraphStyle)**<br />
	* **[FTextStyle](FTextStyle)**<br />
* **CharacterStyle**<br />

		* **FDynamicColor**<br />
			* **color** : [Transform](Transform)\<int\><br />

* **TagName**<br />

* **LangAttribute**<br />


	* **ParagraphWidth**<br />
		Max width of the paragraph<br />
		* **width** : [Transform](Transform)\<double\><br />

* **CommonAlignment**<br />

	* **CropWords**<br />
		Crop words that are longer than paragraph width, true by default<br />
		* **crop** : bool<br />

* **InterlineSpacing**<br />

	* **ParagraphMetrics**<br />
		Get paragraph metrics<br />
		* **fn** : (FFormMetrics) -> void<br />

	* **ParagraphEllipsis**<br />
		Paragraph ellipsis bound by width from ParagraphWidth and lines count<br />
		Ignored without ParagraphWidth style and for non-js targets<br />
		fn - truncation callback, true if ellipsis is added<br />
		* **lines** : int<br />
		* **fn** : (**truncated** : bool) -> void<br />

	* **Resolution**<br />
		Change text resolution multiplier<br />
		Can become blurry with resolution > 1.0 but better positioned<br />
		Helpful in cases when you need properly centered text<br />
		Works and makes sense only in js<br />
		* **resolution** : double<br />


* **[TCssStyle](TCssStyle)**<br />
	* **TStyle**<br />
		* **name** : string<br />

	* **TStyleWithSelector**<br />
		* **name** : string<br />
		* **selector** : string<br />


* **ParagraphMargin**<br />
	Important that TCharacterStyle is a sub-type even if it is redundant<br />
	Margin around a paragraph<br />
	* **top** : double<br />
	* **bottom** : double<br />

* **FullWidth**<br />
	Paragraph takes all available width<br />

* **[TCharacterStyle](TCharacterStyle)**<br />
	* **[FTextStyle](FTextStyle)**<br />
* **CharacterStyle**<br />

		* **FDynamicColor**<br />
			* **color** : [Transform](Transform)\<int\><br />

* **TagName**<br />

* **LangAttribute**<br />


	* **[TCssStyle](TCssStyle)**<br />
		* **TStyle**<br />
			* **name** : string<br />

		* **TStyleWithSelector**<br />
			* **name** : string<br />
			* **selector** : string<br />



