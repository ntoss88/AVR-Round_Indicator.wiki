## Description
This is a dual-scale LED temperature indicator based on ATMega48 MCU.
* Each scale can show up to 10 LED
* One scale is for [11..20°C] temperature range, the second one is for [21..30°C] temperature range.
* Lowest LED is blinking when the measured temperature is below 11°C
* Highest LED is blinking when the measured temperature is higher 30°C

## Board design
Directory [BOARD](https://github.com/ntoss88/AVR-Round_Indicator/tree/master/board) contains:
* Sprint Layout file
* Drawings of board

## Source code
Source codes are in [code](https://github.com/ntoss88/AVR-Round_Indicator/tree/master/code) directory.

### Files
* **macro_avr.h** Config and useful macros
* **one_wire** Low level sensor access
* **ds18b20** sending commands and reading the results
* **timer** displaying the resulting temperature