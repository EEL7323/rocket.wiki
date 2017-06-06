## Functional Requirements

1. The user must have two options to access the RU: Card or APP.
2. The user must have sufficient credit to get the Access.
3. The system must be robust to work in offline mode.
4. The system must authenticate the user entrance.
5. Only the closest user can request to enter in the RU.
6. The user must have access to how many people are in the RU. 
7. The users can top up their accounts in the help desk next door to the refectory, on-line through their smart phone app.

## Non Functional Requirements

### System
1. There will be three main components to manage the RU system: The embedded board(EB), a smartphone APP and e server.
2. The embedded board and the APP must be developed in C++.
3. To communicate between server and EB will be established a UART(9600 bps) communication
3. To communicate between EB and APP will be established with a Bluetooth HC-06 module

### Embedded board
1. The EB software has to:
    1. receive a user’s demand (from a smart phone or UFSC card, will be simulated with GPIO interrupt);
    2. store all received information in a local data structure;
        1. Doubly linked List to save the current people at the RU.
        2. Doubly linked List to sync with the server.
        3. Store how many people are in the RU.
    3. check if an unlock command has been received (user has sufficient credit);
    4. generate a Captcha code displayed in the turnstile (the Captcha will be simulated with 2 GPIOS)
    4. unlock the turnstile (in case an unlock command has been received);
    5. synchronize with the host computer from time to time.
2. The turnstile will be simulated with leds

### APP
1. The APP must:
    1. Show the total of people in the refectory (real time information)
    2. Top up the user refectory account
    3. Get access to the refectory (during opening hours only)
    4. Use of finger print access to identify the smart phone’s owner (person who bought the refectory credits)
2. The smart phone app will send the unlock signal to the EB only if:
    1. The finger print read belongs to the smart phone’s owner.
    2. The user has enough credit.
3. The APP will be developed using IDE Qt Creator, QtWidgets mode.

### Server
1. There will be a database based in PostgresSQL.
2. There will be two tables: Employees(id, name, password) and Students(id, name, credits)
2. The credit information is registered also on a web server through a web page using an PostgresSQL database. This information is synchronized from time to time with the smart phone and with the UFSC card.
3. The web server allows employees to top up users refectory account.
