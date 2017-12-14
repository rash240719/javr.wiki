This class extends `JRabbit`.

## `openSendDialog`
Shows a dialog to input a `String` to be queued to the remote RabbitMQ instance.

## `printReceivedMessages`
Wraps the receive method, passing a handler that prints the received message.

## `openOperationSelectionDialog`
Shows an option dialog from where to choose an operation to execute from an r language script.

## `openSendOperationDialog`
Instantiates an `RGUI` class object from which its `openBinaryOperationDialog` method is called, if correct data is input, it proceeds to call the `sendOperation` method of the superclass.