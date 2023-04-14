# Electro-Mechanical Clock
|SL.NO| Electrical Components |Mechanical Components |References|
|-----|---------------------|------------------------|----------|
|1|IC|Roller Bearing| https://www.instructables.com/The-Electro-Mechanical-Clock/|
||LED display |Gears||
||Transistor|||
||Motor|||
||Microcontroller|||
||Resistors|||
||Capacitors|||
||Inductors|||
||PCB|||
||Wires|||
||Transformer|||








## Mechanism 1
The beating heart of the clock is Atmel's ATTiny 85 microcontroller. The ATTiny also serves as the clock for the IC 7493 (this IC is set to count 0-5). 4 of the ATTiny's pins form the 0-9 count and therefore combined we get the minutes.

Every time the microcontroller counts to 0 after 0-9, the 7493 gets a negative which increases its count by 1. Then it counts from 0-5 and after an hour it goes 00 after 59. The 4 bit data from the microcontroller and the IC7493 drive two 7447 IC's. We have two LED displays that combine to show the minutes from 00-59.

Every time the minutes goes to the next clock after 59, the motor is driven which through the gears makes the hour pointer move to the next number. The transformer and the PCB form the power supply system for the clock.