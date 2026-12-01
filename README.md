# FLASHING-OF-LEDS-WITH-LPC-1768

# AIM: 
   To interface and toggle the led with ARM LPC 1768 microprocessor           
           
# COMPONENTS REQUIRED:
##  HARDWARE:
ARM LPC1768
LED
## SOFTWARE:
KEIL MICRO VISION 4.0 IDE

# PROCEDURE:


⮚	Open the Keil software and select the New uvision project from Project Menu as shown below.
⮚	Browse to your project folder and provide the project name and click on save.
⮚	Once the project is saved a new pop up “Select Device for Target” opens, Select the controller (NXP: LPC1768) from NXP (founded by philips) and click on OK.
⮚	Select the controller (NXP: LPC1768) and click on OK.
⮚	As LPC1768 needs the startup code, click on Yes option to include the LPC17xx Startup file.
⮚	Create a new file by file → new to write the program.
⮚	Type the code.
⮚	After typing the code save the file as main.c eg. (abc.c).
⮚	Right click target and Add the suitable files to source group1 and header for the project.
⮚	Add the main.c along with system_LPC17xx.c.
⮚	Build the project and fix the compiler errors/warnings if any.
⮚	Code is compiled with no errors. The .bin file is still not generated.
⮚	Right Click on Target Options to select the option for generating .bin file.
⮚	Set IROM1 start address as 0x2000. Bootloader will be stored from 0x0000- 0x2000 so application should start from 0x2000
⮚	Write	the	command	to	generate	the .bin file	from
.axf file
Command: fromelf --bin projectname.axf --output filename.bin
⮚	in c/c++ → include paths → desktop (00-libfiles).
⮚	.Bin file is generated after a rebuild.
⮚	Check the project folder for the generated .Bin file.

# ADD FILES:
Target1:
Source group1:
Startuplpc17xx.s, main.c (t), delay.c (t), systemlpc17xx.c (t), gpio.c (t)
Header:
Delay.h, stdutils.h, gpioi.h

# PIN DIAGRAM :
  <img width="905" height="586" alt="image" src="https://github.com/user-attachments/assets/2c99f636-20a0-431d-8a91-6f352d6d1b30" />


# CIRCUIT DIAGRAM:
 <img width="835" height="455" alt="image" src="https://github.com/user-attachments/assets/83244cd6-a4a4-4ad7-a33b-9af0270a57e8" />

 
## PROGRAM:

```
#include <lpc17xx.h>
#include "delay.h" //User defined library which conatins the delay routines #include "gpio.h"
#define LED P1_29 // Led is connected to P1.29
/* start the main program */ int main()
{
SystemInit(); //Clock and PLL configuration
GPIO_PinFunction(LED,PINSEL_FUNC_0); // Configure Pin for Gpio
GPIO_PinDirection(LED,OUTPUT); // Configure the pin as OUTPUT GPIO_PinWrite(LED,LOW);
while(1)
{
/* Turn On all the leds and wait for 100ms */

GPIO_PinWrite(LED,HIGH); // Make all the Port pin as high
DELAY_ms(100);
GPIO_PinWrite(LED,LOW); // Make all the Port pin as low DELAY_ms(100);
}
}
```
 
# Output:
<img width="647" height="472" alt="image" src="https://github.com/user-attachments/assets/4fb09954-d4b6-47bd-9f05-33de7ce20c5d" />

# Result:
The experiment on toggling an LED with the ARM LPC1768 microcontroller was successfully performed. The LED flashed ON and OFF at regular intervals as programmed, confirming correct interfacing and functioning of the GPIO operations. The code compiled without errors, and all hardware connections were verified to work as expected. The experiment demonstrated the basic use of GPIO for output and timing control using software delays.




