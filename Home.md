# Welcome to the Minimal-Tachometer-Pico-RP2040 wiki!

Before we start we must modify the MCP2515 PCB. 

![MCP2515_mod](https://github.com/cheise/Minimal-Tachometer-Pico-RP2040/assets/59045759/10998dd7-923a-4c6c-96a2-6edd8057130d)

This is needed because the CAN Transreciver Chip ( TJA1050 ) run only with 5V VCC. Connect it with the VBUS Pin 40 on the Raspberry Pico. The MCP2515 Chip is 3,3V compatible. Or you change the TJA1050 Chip with a VP230 Chip, but a cut and wire is cheaper ;) 

The rest of the PCB run with no problems under 3,3V VCC :)