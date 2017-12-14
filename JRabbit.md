## `connectRemote`
Creates a connection to the remote RabbitMQ instance.

## `send`
Receives a string message to be queued in the remote RabbitMQ instance.

## `receive`
Receives a `java.util.function.Consumer<String>` object (which can be a lambda expression) which will be every message's delivery handler.

## `receiveOnce`
Receives a `java.util.function.Consumer<String, Boolean>` object (which can be a lambda expression that returns a boolean value) which will be every message's delivery handler, its only difference with receive is it does not remain listening continously but instead it just does it until a single message comes through.

## `sendOperation`
Receives an array of `Object`s and a `char` object, the array of objects holds the (two) values to be input to r language script.

## `receiveOperations`
Wraps the `receive` method, passing a handler that checks whether it is an unprocessed operation request, proceeds to print the received operation on console, creates an `Operation` object parsing a `Gson` from the `String` received in the message from the queue, executes the respective operation from the `RIntermediary` class, sets the result to an operation object, creates a new json String with the newly added result and sends it back for the client to receive.

## `receiveResults`
Wraps the `receive` method, passing a handler that checks whether it is a processed operation request, proceeds to print the received result on console, creates an `Operation` object parsing a `Gson` from the `String` received in the message from the queue, concatenates the values into a result message `String` and prints it on a message dialog.