The main purpose of the server is to provide a backup and sync mechanism to the embedded board.

To do that it has three main components: Web server, Database and Embedded Board Interface

All of the components were developed in python.
* The choosen web server was Flask, for its simplicity and size. 
* The database was PostgresSQL because of the developer knowledge on it.
* To do the communication via UART, a python library (serial) was used.

![Server Diagram](https://github.com/EEL7323/rocket/blob/master/doc/server-diagram.png)

***

## Postgres
The postgres is in the raspberry pi. Can be acessed via localhost at port 5432.

The schemes are the following:

### Employees

| Id         | Name   | Password |
|------------|--------|----------|
| int serial | string | string   |

### Students

| Id         | Name   | credit|
|------------|--------|----------|
| int serial | string | int      |

***

## UART

* The uart parameters are all the defaults with the Baud Rate off 9600bps.
* The server answer to two commands in the ASCII format: **Read('r')** and **Write('w')**.
* After a command it waits for a two character id.
* In a **Read** it will answer with the credit of the correspondent id, also in ASCII.
* In a **Write** the server needs three more characters that will be the new credit to that id. In a Write the server does not acknowledge the embedded board.

### Examples:
Read the credit of the student with id 01 (currently he has 10 credits):
* Embedded board sends: **'r''01'**
* Server response: **'10'**

Write 6 credits in the student with id 05(currently he has 1 credit)
* Embedded board sends: **'w''01''006'**
* Server response: Nothing (but now student 06 has 6 credits)

***

## Flask
The flask is responsible to render the html pages and query to the database accordingly.

To access the page, in the same LAN(@UFSC's spacelab) the IP is  **192.168.1.60**. If the access is via a Linux distro the DNS can be used: **rocket.local**.

* The login appear. To login user the credentials: **mfrata:sudofrata**

![Login Page](https://github.com/EEL7323/rocket/blob/master/doc/login-page.png)

* After a successful login the employee will be redirected to the search page.

![Search Page](https://github.com/EEL7323/rocket/blob/master/doc/search-page.png)


* Typing a registered id shall redirect to the student page.
* In this page the employee can update the credit. After the update action the page will refresh with the new credit.

![Student Page](https://github.com/EEL7323/rocket/blob/master/doc/student-page.png)

***
