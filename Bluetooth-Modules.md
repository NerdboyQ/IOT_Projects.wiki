## Module Types
### HC-05
_Bluetooth v2.0 Classic Module_
* Usually 6 pin header


### HC-06
_Bluetooth v2.0 Classic Module, slave only_
* Usually 4 pin header

### HM-10
_Bluetooth v4.0 LE (Low Energy) Module_
* Usually 4 pin header

## Common
#### AT MODE
| Module | Arduino |
|:------:|:-------:|   
|  TX    |     TX  |
|  RX    |     RX  |
|  VCC   |     5V  |
|  GND   |     GND | 
 > NOTE : _The HC-05 & HC-06 modules will need the key pin connected to ground before booting up._

## AT Commands
_Some of the syntax is dependent on the module type_
#### Common Commands
| **Command** | **Expected Result** | **Description** |
|:-----------:|:-------------------:|:----------------| 
|    AT       |         OK        |Checks for valid AT mode and powering|
| AT+NAME?    |      Device Name  |Requests for the module programmed name|
| AT+ADDR?    |  XX:XX:XX:XX:XX   |Requests for the module Bluetooth address|
| AT+RESET    |       ---         |Resets the module saving the new settings|