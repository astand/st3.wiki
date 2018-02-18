Welcome to the st3 wiki!

st3 is an electronic device for performing GPS Tracking functions.

in HW it consists of:

* Stm32f401RB MCU
* GSM 2G Modem - Quectel M66
* GPS Module - Quectel L70
* SPI Flash
 
It can provide navigation information over SMS, GPRS TCP/IP connection.

The bootlaoder function is presented in the app. The firmware can be updated via GPRS data connection.

_**Project cannot be built in IDE, cause there are a bunch of source files that links as outer resources and have not included in repo.**_