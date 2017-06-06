## System

## Embedded Board
### User Demand Routine  
* A 3.3V voltage signal will be applied to the GPIO and the green LED will be turned on to indicated the demand has been received.  
    >Embedded Board Requirement 1.i
### Data Structures  
* The "get" function members will be tested by reading the default values and sending them via UART to a PC.
* The "set" and "remove" function members will be tested by overwriting the default values, reading them using the "get" functions and sending them via UART to a PC.  
    >Embedded Board Requirement 1.ii
### Captcha
* To test the captcha generator, the three GPIOS will be connected to a oscilloscope to verify the logic level. The test executor will send several unlock commands to the Embedded Board and check if a random value is generated each time in the GPIOS.  
    >Embedded Board Requirement 1.iv
### Turnstile Unlock
* To test the turnstile unlock, the executor will send several unlock commands to the Embedded Board, the Embedded Board will then generate a captcha code and the excecutor will then use buttons to enter the captcha read and will verify through a led if the turnstile has been unlocked.
    >Embedded Board Requirement 1.v


## APP

## Server