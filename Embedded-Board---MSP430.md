The embedded board has the objective of control the access to RU and update users info on the data structure and synchronize with server. That means, it controls the requests from smartphone app and the card.

The image below is an [use case diagram](https://en.wikipedia.org/wiki/Use_case_diagram) that demonstrates better the interaction between card, app and server.

![Use case](https://github.com/EEL7323/rocket/blob/master/doc/Embedded_board_use_case_diagram.png)

In this project is used [MSP430 board](http://www.ti.com/lsds/ti/microcontrollers-16-bit-32-bit/msp/overview.page?HQS=msp430) from [Texas Instruments](http://www.ti.com/).

## Embedded Board Structure
The system is divided in 10 classes, shown below:

![Class Diagram](https://github.com/EEL7323/rocket/blob/master/doc/Embedded_board_class_diagram.png)

* Node  
 Class responsible to point for an element of the list.

* List  
 Class responsible to save all students' individual information.

* UART  
 Setup the UART interface to receive and transmit data byte to byte.

* Bluetooth  
 Responsible to handles the receive data from UART, and transmit commands to the app.

* DataManagement  
 Handles list data.

* ServerCommunication  
 Responsible for communication between server and MSP430.

* TicketGateControl  
 Open and close RU access.

* Port  
 Configure and enable access to board GPIO.

* Clock  
 Set system clock.

* Watchdog  
 Set board watchdog.  
  
## Embedded Board Sequence Diagram

Text here
![Sequence Diagram](https://github.com/EEL7323/rocket/blob/master/doc/sequenceDiagramEmbeddedBoard.png)