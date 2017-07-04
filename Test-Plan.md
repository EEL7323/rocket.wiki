## 1. System

### 1.1 User two option entrance
* Run Tests 2.5 and 3.1
> Functional requirement 1

### 1.2 User credit entrance
* Run Tests 2.3 and 3.1
> Functional requirement 2

### 1.3 Offline mode
* Turn off the raspberry and see if the system still works.
> Functional requirement 3

### 1.4 User authentication
* Run Tests 2.4 and 3.1
> Functional requirement 4

### 1.5 People inside the RU
* Open the app and verify if the number of students is the number of nodes in the list
> Functional requirement 5

### 1.6 Credit update
* Run Tests 3.1and 4.3
> Functional requirement 6

## 2. Embedded Board
### 2.1 User Demand Routine  
* A 3.3V voltage signal will be applied to the GPIO and the green LED will be turned on to indicated the demand has been received.  
    >Embedded Board Requirement 1.i
### 2.2 Data Structures  
* The "get" function members will be tested by reading the default values and sending them via UART to a PC.
* The "set" and "remove" function members will be tested by overwriting the default values, reading them using the "get" functions and sending them via UART to a PC.  
    >Embedded Board Requirement 1.ii
### 2.3 Checking if a user has sufficient credit
* One of the default students in the list will have 0 credits. When the request for the user gets to the board it must be denied (red led turned on).
    >Embedded Board Requirement 1.iii
    >System Requirement 2
### 2.4 Captcha
* To test the captcha generator, the three GPIOS will be connected to a oscilloscope to verify the logic level. The test executor will send several unlock commands to the Embedded Board and check if a random value is generated each time in the GPIOS.  
    >Embedded Board Requirement 1.iv
    >System Requirement 5
### 2.5 Turnstile Unlock
* To test the turnstile unlock, the executor will send several unlock commands to the Embedded Board, the Embedded Board will then generate a captcha code and the excecutor will then use buttons to enter the captcha read and will verify through a led if the turnstile has been unlocked.
    >Embedded Board Requirement 1.v
### 2.6 Synchronize with Host Computer from time to time
* The board will write data to the Host Computer and read it back. After reading it, the data will be sent via UART to a PC to be verified.
    >Embedded Board Requirement 1.vi
### 2.7 APP communication
* The board will communicate with the app between an UART Channel, given that Bluetooth Module transmit and receive data by an uart channel. The APP will send one command for any different action, to log the app will send a command which value is 0, to the board understand that the registry will send soon. If registry is valid the board send 1 to the app, otherwise the board send 0.
* To require the RU access, app sends command 1, if the registry is value and have credit, the board will return the number of students inside RU, and open turnstile. 

>Embedded Board Requirement 1.vii


## 3. APP
### 3.1 Communication with Embedded Board
Connect automatically with the embedded board when the application is started.

> APP requirement 1.i

Send a valid registration to the board to access the APP system and verify if the number of people in the refectory showed is the same of the real value.

Guarantee that the value is sent just after the communication is succesful established with the board.

> APP requirement 1.iii
> System Requirement 4

Send a transition request to the board and insert the captcha showed on the LEDS. If the code inserted is equals the captcha, send an open command to the board to open the turnstile. Some wrong values should be inserted to test the communication behavior.

Request a credit recharge sending a value to the board and verify if the variable was updated successfully.

## 4. Server
### 4.1 Communication with Embedded Board
> System requirement 3

With a FTDI open a serial console in a computer with 9600 baudrate. Send the string "w05010r05". The number 10 should appear in the screen

### 4.2 Database 
> Server requirements 1 and 2

In a computer with a linux and postgres installed and in the same network(LAN) of the raspberry pi, open a terminal and type the following command.

`psql -h 192.168.1.60 -d rocket_server -U mfrata`

Then the password: `sudofrata`

Then to view the students table the following command:

`select * from students`

It should appear a table format with the columns (id, name, credit)

To view the employees table type the following command:

`select * from employees`

It should appear a table format with the columns (id, name, password)

### 4.3 Web Site
> Server requirements 3 and 4

In a computer in the same LAN as the raspberrypi, open a web browser and go to rocket.local or 192.168.1.60.

* At the Login page type:`ufsc` for username and `sudoufsc` for password.
* In the search field type `05`.
* At the student page, in the update credit field type 30 and hit the button "update".
* The credit of the student 05 should be 30 now.