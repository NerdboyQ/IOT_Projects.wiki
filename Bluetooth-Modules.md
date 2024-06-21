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
> _Most Important_   

| **Command** | **Expected Result** | **Description** |
|:-----------:|:-------------------:|:----------------| 
|    AT       |         OK          |Checks for valid AT mode and powering  |
| AT+NAME?    |      Device Name    |Requests for the module programmed name|
| AT+ADDR?    |   XX:XX:XX:XX:XX    |Requests for the module Bluetooth address|
| AT+RESET    |         ---         |Resets the module saving the new settings|

#### _HM-05 /HC-06 Specific_
| **Command** | **Expected Result** | **Description** |
|:-----------:|:-------------------:|:----------------| 
| AT+NAME=XXX |         OK          |Sets the for the modules name          |
| AT+VERSION? |         OK          |Requests for the modules version       |
| AT+UART?    |         XXXX        |Requests for the module programmed baudrate|  
| AT+UART=XXXX,X,X|         XXXX    |Sets the module programmed baudrate, stop bit, and parity bit|  
| AT+ROLE?    |     0, 1, or 2      |Requests the bluetooth mode: 0->slave, 1->master, 2->Slave Loop|
| AT+PSWD?    |         XXXX        |Requests the 4 digit pin for pairing, `1234` id the default|
| AT+PSWD=XXXX|        Set:OK       |Sets the 4 digit pin for pairing|

#### _HM-10 Specific_
| **Command** | **Expected Result** | **Description** |
|:-----------:|:-------------------:|:----------------| 
| AT+NAMEXXX  |          OK         |Sets the for the modules name          |
| AT+VERR?    |          OK         |Requests for the modules version       |
| AT+BAUD?    |         XXXX        |Requests for the module programmed baudrate| 
| AT+BAUDX    |         XXXX        |Sets the module programmed baudrate|   
| AT+MODE?    |      0, 1, or 2     |Requests for the module work mode: 0->transmission, 1->PIO collection, 2->remote control. Default: 0| 
| AT+MODEX    |         XXXX        |Sets module work mode|   
| AT+ROLE?    |        0 or 1       |Requests the bluetooth mode: 0->peripheral, 1->center|
| AT+PASS?    |         XXXXXX      |Requests the 6 digit pin for pairing, `000000` id the default|
| AT+PASSXXXXXX|        Set:OK      |Sets the 6 digit pin for pairing|
   > NOTE: Assigning values for these fields for HC-05 & HC-06 requires an `=` then the value, \
      but for HM-10 modules, the `=` is not required. \
      e.g. `AT+NAME=BtDevice` vs `AT+BAUDBtDevice`    

|**HM-10 BAUD**| **Value**|
|:------------:|:--------:|
|      0       |   9600   |
|      1       |  19200   |
|      2       |  38400   |
|      3       |  57600   |
|      4       |  115200  |
|      5       |   4800   |
|      6       |   2400   |
|      7       |   1200   |
|      8       |  230400  |
> NOTE: Default: 0(9600)   

For more details on the commands:   
   * [HC-05 AT Command Set](https://s3-sa-east-1.amazonaws.com/robocore-lojavirtual/709/HC-05_ATCommandSet.pdf)   
   * [HM-10 AT Command Set](https://people.ece.cornell.edu/land/courses/ece4760/PIC32/uart/HM10/DSD%20TECH%20HM-10%20datasheet.pdf)
