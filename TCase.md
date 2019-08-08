## Flow Wiki<br />

### **TCase**<br />

Picks the best case based on how much space is available.<br />
The sizes define the ideal size range for the correspond case.<br />
The length of the sizes has to match the cases.<br />
The sizes should reflect the minimum and maximum box that is useful the corresponding case.<br />
Example: If we have a small version of a UI that does not require more than 100x100 pixels,<br />
and then a bigger one, we can do this to automatically choose the best one based on the<br />
available space:<br />
TCase( [ TFixed(100.0, 100.), TGroup2(TFixed(100.0, 100.0), TFillXY())], [ small, big ] )<br />
* **sizes** : \[ [Tropic](Tropic) \]<br />
* **cases** : \[ [Tropic](Tropic) \]<br />

