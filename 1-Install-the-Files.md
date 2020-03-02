## Installing the Application and Driver Files into Hubitat Environment

### Before you begin
Before beginning the file installation, complete the following steps:

1. **Install the Kasa Devices**.  Install the devices using the Manufacturer's instructions and the Kasa Application.

1. **Assign Static IP Address**:  For each device, assign a Static (or Reserved) IP address on your LAN.  This precludes the IP from being changed and causing communications problems.

### Installing the files
1. **Device Drivers**:  Install the device drivers (inks below) for your devices in accordance with the Hubitat Instructions at: [HE Driver Installation](https://docs.hubitat.com/index.php?title=How_to_Install_Custom_Drivers).  The driver file links are contained below:

    * **HS100, HS103, HS105, HS200, HS210, KP100**:  https://raw.githubusercontent.com/DaveGut/Hubitat-TP-Link-Integration/master/DeviceDrivers/TP-LinkPlug-Switch(Hubitat).groovy
    * **HS110**:  https://raw.githubusercontent.com/DaveGut/Hubitat-TP-Link-Integration/master/DeviceDrivers/TP-LinkEM-Plug(Hubitat).groovy
    * **KP200, HS107, KP303, KP400**:  https://raw.githubusercontent.com/DaveGut/Hubitat-TP-Link-Integration/master/DeviceDrivers/TP-LinkMulti-Plug(Hubitat).groovy
    * **HS300**:  https://raw.githubusercontent.com/DaveGut/Hubitat-TP-Link-Integration/master/DeviceDrivers/TP-LinkEM-Multi-Plug(Hubitat).groovy						
    * **HS220**:  https://raw.githubusercontent.com/DaveGut/Hubitat-TP-Link-Integration/master/DeviceDrivers/TP-LinkDimmingSwitch(Hubitat).groovy
    * **KB100, LB100, LB110, KL110, LB200, KL50, KL60**:  https://raw.githubusercontent.com/DaveGut/Hubitat-TP-Link-Integration/master/DeviceDrivers/TP-LinkWhiteBulb(Hubitat).groovy
    * **LB120, KL120**:  https://raw.githubusercontent.com/DaveGut/Hubitat-TP-Link-Integration/master/DeviceDrivers/TP-LinkCTBulb(Hubitat).groovy
    * **KB130, LB130, KL130, LB230**:  https://raw.githubusercontent.com/DaveGut/Hubitat-TP-Link-Integration/master/DeviceDrivers/TP-LinkColorBulb(Hubitat).groovy

1. **Application File**:  _(This step is not required for a Manual Installation.)_  Install the application file in accordance with the Hubitat Instructions at: [HE Application Installation](https://docs.hubitat.com/index.php?title=How_to_Install_Custom_Apps) _**completing steps 1 through 5 only**_.  Application file: https://raw.githubusercontent.com/DaveGut/Hubitat-TP-Link-Integration/master/Application/TP-LinkHubitatApplication.groovy

## Next:
* **Manual Installation**:  Provides a stand-alone install for each device.  Does not have any automated IP address recovery.  Link: [Manual Installation](https://github.com/DaveGut/Hubitat-TP-Link-Integration/wiki/2-Device-Manual-Installation)
* **Integrated Installation**:  Uses the Application in a parent-child relationship.  Proides for an automated IP address recovery.  Link:  [Hubitat Application Installation](https://github.com/DaveGut/Hubitat-TP-Link-Integration/wiki/Installing-the-Kasa-Local-Integration-application-into-Hubitat)