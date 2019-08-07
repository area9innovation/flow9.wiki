## Flow Wiki<br />

### **MAutoCompleteStyle**<br />


* **[MTextInputStyle](MTextInputStyle)**<br />

* **MCompletionFn**<br />
	Material copy of TCompletionFn<br />
	Use fixed sizes for scroll to work properly<br />

	* **fn** - (**match** - SentenceMatch, **selected** - bool, **setWord** - (SentenceMatch) -> void) -> [Material](Material) <br />


* **TCompletionFn**<br />

* **MSentenceMatcher**<br />
	Custom sentence matching function<br />

	* **matcher** - (**sentences** - \[string\]) -> SentenceMatcher <br />
	* **fn** - (**matcher** - SentenceMatcher, **input** - string, **maxHits** - int, **prefix** - bool, **exhaustive** - bool, **position** - int) -> \[SentenceMatch\] <br />


* **MPreparedSentenceMatcher**<br />
	pre-built custom sentence matcher. When it is defined, the 'matcher' function of MSentenceMatcher is not used.<br />

	* **matcher** - [Transform](Transform)\<SentenceMatcher\> <br />


* **MDictionary**<br />
	Dictionaries for auto completion<br />
	See dictionaries field comments in MAutoComplete above for more info<br />

	* **dictionaries** - \[string\] <br />


* **MCurrentMatches**<br />
	Dictionary id, sentence id, sentence hit<br />

	* **fn** - (\[Triple\<int, int, SentenceMatch\>\]) -> void <br />


* **TMatchedHandler**<br />

* **MShowAllOnEmpty**<br />
	Shows all the sentences when input is empty<br />
	(MMaxResults win over this, i.e., if it's not set, only first 10 sentences will be shown)<br />



* **MMaxResults**<br />
	Amount of suggested results (10 by default). -1 to remove limit<br />

	* **results** - int <br />


* **MAutoSelect**<br />
	Always select one of the possible results<br />



* **MIncludeSpaces**<br />
	Include spaces in autocompletition<br />
	False for multiline<br />

	* **includeSpaces** - bool <br />


* **MSuggestionsBackgroundStyle**<br />
	Background of the suggestions dropdown<br />

	* **style** - \[[TGraphicsStyle](TGraphicsStyle)\] <br />


* **MTextInputOutOfPopup**<br />
	Do not put MTextInput into popup.<br />



* **MInputNoLeftBorder**<br />
	Set 0. to left border.<br />



* **MSuggestionsOnTop**<br />
	Puts suggestions area on top of input<br />



* **MSuggestionInLine**<br />
	Shows the best suggestion into input area. It may be approved by "enter"<br />

	* **showPopup** - bool <br />


