# Compatible Boards
The only boards I have tested this on are as follows:
* Arduino "Genuino" Uno
* Linksys LinkIt One
* OSEPP Uno R1
# Wiring
The wiring in ReadAndWrite is mostly contained in the top of the program in comments, and can likely be easily ascertained from looking at `void setup()`, but I'll explain it here anyway.
## RFID Sensor Wiring
The RFID sensor I'm working with uses SPI for communication, along with a reset port. Wiring is as follows on an Arduino Uno or compatible:
* SCK - 13
* MISO - 12
* MOSI - 11
* SDA/SS/CS - 10*
* RST - 9*
Disclaimer (*) = Can be reconfigured on lines 36-37 or by changing `#define RST_PIN` or `#define SS_PIN`.
## LED Wiring
* Green LED - 8
* Red LED - 6
* Blue LED - 5
* Write Override (When High) - 4*
* Unauth Override (When High) - 3*
Disclaimer (*) = Will perform its function when that pin is high, or randomly if you forget to pull it to ground.
## OLED Screen Wiring
Pick the main I2C SCK/SDA ports on your board. Not much I can do to help you.