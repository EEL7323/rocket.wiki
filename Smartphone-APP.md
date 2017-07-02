## Introduction

The smartphone APP has the objective of create an interface between user and the RU access system. That means, the application will allow the transitions of enter or leave the restaurant, see the number of people using the lunch and dinner services and recharge the user credits.

The image below is an [use case diagram](https://en.wikipedia.org/wiki/Use_case_diagram) that demonstrates better the interaction between user and system.

![Use case](https://github.com/EEL7323/rocket/blob/master/doc/useCaseDiagramAPP.png)

In this project the [QtCreator](https://www.qt.io/ide/) was used as IDE of development, allowing the use of C++ as main programming language and generating the facility of the interface creation.

## Smartphone App structure

The smartphone app is divided in five classes, that are responsible to do all system work properly.

![Class diagram](https://github.com/EEL7323/rocket/blob/master/doc/classDiagram-APP.png)

The [class diagram](https://en.wikipedia.org/wiki/Class_diagram) above shows not only the classes attributes but also its methods.

* Login  
Responsible to read and validate (throught a bluetooth connection with the embedded board) the user registration.
* OpionsHandler  
This class shows the user options that the system provide, like: transition, recharge and people using RU services.
* Bluetooth  
Its main funcionalities are: search for the bluetooth board; pair and connect to it; send and receive messages to and from the board.
* Recharge  
Responsible to made the interaction between APP and embedded board the recharge the credits user.
* Transition  
Used to provide the functionality of enter and leave the restaurant. 

## Smartphone App functionality

When the app starts, the discovery to the bluetooth board begins automatically. At the first time, when both devices aren't paired, this process might take around 30 seconds, because the user must insert the PIN code to allow the connection with another device. Otherwise, if the bluetooth board already is paired with the smartphone, the bluetooth connection occurs in a few seconds. When the app is closed, this connection is killed.

After this, the user is allowed to insert his registration and login into APP. This process includes send the registration to the board throught bluetooth to be validated. A response is sent to the smartphone, and if the registration exists on the data sctruture, the user is redirected to the option handler window.

The following diagram demonstrates well how the objects interact with each other inside the smartphone app.

![Sequence diagram](https://github.com/EEL7323/rocket/blob/master/doc/sequenceDiagramAPP.png)

