Below is the page for the a multi-plug (HS300) with Energy Monitor functions.
![Kasa Energy Monitor Plug Device Page](https://github.com/DaveGut/Hubitat-TP-Link-Integration/blob/master/Images/EMmulti-plug.png)
### Command Notes:
* **SetPollFreq**: Allows user to set a fast polling frequency in seconds.  "0" turns off fast polling,  A value less than 5 is converted to 5. If the Preference "Enable Energy Monitor Function" is true (blue), then this controls the quick polling of the energy usage; otherwise, the command controls switch monitoring.
  * **Intended use**:  For use in Rule machine.  It is recommended to turn off when not in use.  This can also be done via a rule.
  * **Note**: Fast polling has high impact on Server operations and may be the cause of perceived server slowdowns.  Investigate this by disabling fast polling and re-evalutating the hub.
### Current State Notes:
* **power**: Current power draw in Watts.
* **all other energy stats**:  Power consumption in Kilo Watt Hours.
### Preferences Notes
* **Device IP**:  This tile appears only when device is installed manually.
* **For multiPlug, the number of the plug**: (multi-plugs) This tile appears only when device is installed manually.
* **Enable Energy Monitor Functions**: Sets whether the device will poll and track energy usage and power drain of the device (plug or individual plug in a multi-plug.
* **Enable debug Logging**: Enables debug-level logging for 30 minutes.