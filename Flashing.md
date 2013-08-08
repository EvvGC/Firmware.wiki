# How to flash the evvgc firmware

WARNING: Do not connect motor power while plugged in to UART1. Having both connected at the same time will blow a FET and possibly damage other components. 

1. Start with the usb/uart adapter disconnected from the PC. 

2. Connect UART1:
 	* a. On most adapters (including the ) TX to RX and RX to TX 
*  	  (some adapters work with TX-TX and RX-RX instead)
*  	b. Ground
*  	c. 3.3v power (do not use 5v)*
	
3. Jumper on Boot0, leave Boot1 and NRST unjumpered. You can bridge NRST any time if you want to reboot.

4. Plug usb/uart into PC. There will be no light on the evv board.

### On Windows:
5a. Launch STM Flash Demo**:
	Esnure the correct COM port is selected 
	Parity should be set to even (this is default).
	152000 baud
	Click Next>Next>Next>Next
	
### On Linux:
5b. See [stm32flash](https://code.google.com/p/stm32flash/) (requires compling, works via terminal)

_Note: Some people have found it's necessary to hit the nrst reboot just prior to initiating the flash process._
	
6. When it's working, a green light will come on. Disconnect from UART1 when the process completes. Do not connect motor power until UART1 is disconnected. Having both connected at the same time will blow a FET and possibly damage other components. 

*Some v1.2 boards have two resistors on the backside. These must be removed when using 3.3v. 	
**Version 2.6 may give you problems. Use v2.5 or 2.2.
