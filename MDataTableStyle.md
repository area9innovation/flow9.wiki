## Flow Wiki<br />

### **MDataTableStyle**<br />

* **MListSelection**<br />
	* **enabled** : [Transform](Transform)\<bool\><br />
	* **multiple** : bool<br />
	* **toggle** : bool<br />
	* **selected** : DynamicBehaviour\<\[ int \]\><br />

* **MListSelectionEnabled**<br />
	* **enabled** : [Transform](Transform)\<\[ [Transform](Transform)\<bool\> \]\><br />

* **MPagination**<br />
	Style adds footer with pagination<br />
	* **current** : DynamicBehaviour\<int\><br />
	* **rowsPerPage** : \[ int \]<br />

* **MPaginationAutoScaling**<br />
	Style inspects the available vertical space, and defines the number of rows accordingly -<br />
	assuming fixed height rows (48 dp default and 32 dp for MCondensed style)<br />

* **MCondensed**<br />
	Style for slimmer rows (height = 32 dp)<br />
	* **condensed** : bool<br />

* **MSortingDefault**<br />
	Style for default sorting: columnIndex, isAscending<br />
	* **sorting** : DynamicBehaviour\<MSortingParam\><br />

* **MFullWidth**<br />
	Style for expand space between columns to full width<br />

* **MFullWidthAdvanced**<br />
	Style for increase width of columns (a multiple of 8), keeping the ratio of widths, to full width<br />

* **MInCard**<br />
	Adds elevation and background to table<br />

* **MOnListClick**<br />
	* **enabled** : [Transform](Transform)\<bool\><br />
	* **onClick** : (int) -> void<br />

* **MMinTableHeigth**<br />
	Style to define a minimum height<br />
	* **height** : double<br />

* **MSingleSelection**<br />
	Helpers for easier selection, for advanced stuff use MListSelection<br />
	* **selected** : DynamicBehaviour\<int\><br />

* **MMultiSelection**<br />
	* **selected** : DynamicBehaviour\<Set\<int\>\><br />

* **MSelectedBackgroundStyle**<br />
	MSelectedX styles works only with MListSelection() state<br />
	* **style** : \[ [TGraphicsStyle](TGraphicsStyle) \]<br />

* **MCurrentPage**<br />
	Allows inspect or change page number<br />
	* **page** : DynamicBehaviour\<int\><br />

* **MGoToIndex**<br />
	Set number of row to show<br />
	* **index** : DynamicBehaviour\<int\><br />

* **MHeaderActions**<br />
	Adds an additional header to table or replaces current. Avoid using height fillers in actions when MPaginationAutoScaling is present.<br />
	* **actions** : [Material](Material)<br />
	* **style** : \[ [MDataTableHeaderActionsStyle](MDataTableHeaderActionsStyle) \]<br />

* **MCheckBoxSelection**<br />
	* **style** : \[ [MCheckBoxSelectionStyle](MCheckBoxSelectionStyle) \]<br />

* **MRowHeight**<br />
	Style for rows with a specified height<br />
	* **height** : double<br />

* **MHeaderRowHeight**<br />
	* **height** : double<br />

* **MHoverEnabled**<br />
	Disable hover<br />
	* **enabled** : [Transform](Transform)\<bool\><br />

* **MClickEnabled**<br />
	Disable any mouse interaction without making component disabled<br />
	* **enabled** : [Transform](Transform)\<bool\><br />

* **MRowSpacing**<br />
	* **spacing** : double<br />

* **MNoSeparators**<br />

* **MNoFooter**<br />
	Removes footer area. Ignored if pagination is on.<br />

* **MHideAutoPaginationFooter**<br />
	Hides footer in case of MPaginationAutoScaling and all rows are on one page.<br />

* **MExpandRow**<br />
	Enabled or disable row expansion<br />
	* **enabled** : [Transform](Transform)\<bool\><br />

* **TScrollEnabled**<br />
	* **enabled** : [Transform](Transform)\<bool\><br />

* **TScrollPosition**<br />
	* **position** : DynamicBehaviour\<Point\><br />

* **MListReorder**<br />
	* **order** : DynamicBehaviour\<\[ int \]\><br />
	* **enabled** : [Transform](Transform)\<bool\><br />

* **MListReorderHideIcon**<br />
	Hide "drag_handle" icon which added automatically by MListReorder style<br />

* **MHeaderStyle**<br />
	Style to define DataTable headers background and text style. textStyleSelected is useless, it is here for compability reasons.<br />
	* **background** : \[ [TGraphicsStyle](TGraphicsStyle) \]<br />
	* **textStyle** : \[ [MEllipsisTextStyle](MEllipsisTextStyle) \]<br />
	* **textStyleSelected** : \[ [MTextStyle](MTextStyle) \]<br />

* **MFixedRow**<br />
	Add this cols as a first fixed row<br />
	* **show** : [Transform](Transform)\<bool\><br />
	* **cols** : \[ [Material](Material) \]<br />
	* **style** : \[ [MFixedRowStyle](MFixedRowStyle) \]<br />

* **MListSorted**<br />
	Returns new sequence of rows indexes if data was sorted<br />
	* **newOrderCallback** : (\[ int \]) -> void<br />

* **MRowBackgroundStyle**<br />
	Add background for each row by row number (zero based)<br />
	* **fn** : (**rowIndex** : int) -> \[ [TGraphicsStyle](TGraphicsStyle) \]<br />

* **MExternalSort**<br />
	For external sorting (SQL sorting for example). Turns off sorting in MDataTable but keeps column header sorting icon.<br />
	Sorting params (columnIndex, ascending) use from MSortingDefault<br />

* **MWidthByContent**<br />
	Sets column width by content width. Overrides "width" parameter and MMaxWidth.<br />

* **MNoCrop**<br />

* **MShowRowNumbers**<br />
	Adds a column to the left with row numbers<br />

* **MRowsPerPage**<br />
	Only inspects current rows per page<br />
	* **rowsPerPage** : DynamicBehaviour\<int\><br />

* **MUpdateSorting**<br />
	Updates sorting every n ms<br />
	* **delay** : int<br />

* **MDataTableInnerScroll**<br />
	* **mode** : [MDataTableScrollMode](MDataTableScrollMode)<br />
	* **style** : \[ [MScrollStyle](MScrollStyle) \]<br />

* **MEnabled**<br />
	Disables inner clickable materials in most of the components<br />
	* **enabled** : [Transform](Transform)\<bool\><br />

