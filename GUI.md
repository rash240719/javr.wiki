This class shows the calculator's main `GUI`.

## `showMainMenu`
Shows a menu where the user can either close javr by choosing the option `Sleep -.-zzz` or choose one of two versions of the calculator: 
* Local: which does not employ RabbitMQ for r language operations, but instead calls the scripts directly from the very client.
* Distributed: which makes use of a remote RabbbitMQ instance between one javr client instance and one javr server instance for queuing operation computing requests.

## `showLocalMenu`
Shows javr's local version's menu, including the following options:
* Send: allows the user to input and send a string message to the RabbitMQ remote.
* Receive: receives and prints string messages from the RabbitMQ remote.
* Say hello from r scripts: executes and r script from where the message "Hello World!!!" is printed in console.
* Operate Arithmetic: displays a menu where the user can choose whether to operate an addition, subtraction, product or division as well as going back to the local menu.
* Go back: Return to the main menu.

## `showDistributedMenu`
Shows javr's distributed version's menu, including the following options:
* Operate Arithmetic: displays a menu where the user can choose whether to operate an addition, subtraction, product or division as well as going back to the distributed menu.
* Receive operations: receives and attends operation requests from the RabbitMQ remote by calling the respective r language scripts for each operation.
* Go back: Return to the main menu.