Welcome to the CANopenMasterPlatform wiki!


The canOpenBUS.py is the main file of this repository and this is a flowchart of how it works.
![](https://github.com/Pateman16/CANopenMasterPlatform/blob/master/flowChartCANopenMotors.PNG)

In the getModel() function it is needed a raspberry pi with a sensehat that sends out pitch and roll.
For further documentation on how the Kollmorgen motors work with CANopen see: [Kollmorgen AKD CANopen](https://www.kollmorgen.com/en-us/products/drives/servo/akd/)

The CANopen for python is based upon Christian Sandbergs [CANopen for python](https://github.com/christiansandberg/canopen)

The CAN communication is done with Ixxat's CAN-To-USB device

