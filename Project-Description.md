# System Description

![Product Tree](https://github.com/EEL7323/rocket/blob/master/doc/product_tree.png)

The image above shows the product tree of the RU System Access. From that we can see that the system is divided into three main parts:

* [MSP430](https://github.com/EEL7323/rocket/wiki/Embedded-Board---MSP430)
* [Smartphone APP](https://github.com/EEL7323/rocket/wiki/Smartphone-APP)
* [Raspberry pi Server](https://github.com/EEL7323/rocket/wiki/Raspberry-Pi-Server)

The following image describe how the system interfaces between the parts and the student:

![Interfaces](https://github.com/EEL7323/rocket/blob/master/doc/cpp-interfaces.png)

The student can enter the RU using two options: the APP or the RFID card.

When he solicits to enter, the id will be sent to the MSP(via app or card). If he has sufficient credits he will be allowed to enter. His credits will be decremented.

The MSP controls every student data, and the total number of students inside.

From time to time the MSP synchronizes with the server at the raspberry pi

The full requirements can be seen [here](https://github.com/EEL7323/rocket/wiki/Requirements).

# Project Management

To manage the project we assigned responsabilities to each one of the members:
* [Bruno Eiterer](https://github.com/brunoeiterer) - Embedded Board and its communication with server
* [Bruno Griep](https://github.com/brunogriep) - Embedded Board and its communication with the app
* [Elço Santos Jr](https://github.com/esantosjr) - Smartphone APP
* [Matheus Frata](https://github.com/mfrata) - Server

Also each member has to do the documentation, test planning and test execution of your module.

We used the [Projects](https://github.com/EEL7323/rocket/projects/1) tab on github to control our tasks.

Each task is a issue/card on the board that came of the WBS below:

![WBS](https://github.com/EEL7323/rocket/blob/master/doc/wbs.png)