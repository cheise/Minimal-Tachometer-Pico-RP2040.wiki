# Welcome to the Minimal-Tachometer-Pico-RP2040 wiki!

## MCP2515 PCB

Before we start we must modify the MCP2515 PCB. 

![MCP2515_mod](https://github.com/cheise/Minimal-Tachometer-Pico-RP2040/assets/59045759/f46afd1a-cd95-426f-b983-8ffb8d89afbf)


This is needed because the CAN Transreciver Chip ( TJA1050 ) run only with 5V VCC. Connect it with the VBUS Pin 40 on the Raspberry Pico. The MCP2515 Chip is 3,3V compatible. Or you change the TJA1050 Chip with a VP230 Chip, but a cut and wire is cheaper ;) The Raspberry Pico is a 3,3V MCU also the mod is required.

The 16 Mhz oscillating quartz is needed for better performance on the CANBUS with 500kps speed (HS-CAN)

The rest of the PCB run with no problems under 3,3V VCC :)

<img width="392" alt="Pinout_MCP2515" src="https://github.com/cheise/Minimal-Tachometer-Pico-RP2040/assets/59045759/b8e8c9d9-2aa9-4ef8-8565-6420e047aaeb">


## DISPLAY

In my case i use a cheap GMG12864-06D Display ( ST7565R Chipset )

![12864-06D](https://github.com/cheise/Minimal-Tachometer-Pico-RP2040/assets/59045759/b5da50cc-5bc1-433f-ad6f-c1aa1ee1196e)

For the backlight i have bridging the "K" pin with VSS and the "A" pin with a 47 ohm resistor to VDD.

You can use a I2C Display, too ( SSD1306 Display I2C 128 x 64 ). See in the sketch for more details. You must comment or uncomment the line "#define USE_I2C" in the sketch.

<img width="398" alt="Pinout_Display" src="https://github.com/cheise/Minimal-Tachometer-Pico-RP2040/assets/59045759/f9f6a6ce-c7f0-4d7e-a488-40bfb890f341">


## OBD2 Connections

The MCP2515 Board connect to the ODB2 Connector of the vehicle with 2 wires, in my case a FORD vehicle, CAN 500 Kbps, ISO 15765-4 und SAE J2284:

MCP2515 "H" ---> PIN 6 of the ODB2 Connector (HSCAN High)

MCP2515 "L" ---> PIN 14 of the ODB2 Connector (HSCAN Low)



## Picture from inside my car:

![inside_car](https://github.com/cheise/Minimal-Tachometer-Pico-RP2040/assets/59045759/eebb1deb-0bc8-47f9-929c-d6d21197a6b0)
