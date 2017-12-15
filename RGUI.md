## `sayHello`
Prints `Hello World!!!` from an r language script into the console.

## `openOperationsDialog`
Shows a menu from where to choose the operation to be executed from among the following options:
* Addition
* Subtraction
* Product
* Division
* Go back:
returns to previous menu

## `openBinaryOperationDialog `
Returns an `Object` array containing either both operands of an operation request or a null pointer, indicating that the operands input was incorrect.

## `showResult`
Receives an `SEXP` object named `result` to be printed in a `JOptionPane` `messageDialog` or prints the string `Your input is incorrect` if the `result` is null.

## `operateAddition`
Receives a string named `operation` containing the name of the operation to be executed and calls `openBinaryOperationDialog` and if this function returns a correct values input, proceeds to execute the `RIntermediary.operate` function passing the string `Addition`.

## `operateSubtraction`
Receives a string named `operation` containing the name of the operation to be executed and calls `openBinaryOperationDialog` and if this function returns a correct values input, proceeds to execute the `RIntermediary.operate` function passing the string `Subtraction`.

## `operateProduct`
Receives a string named `operation` containing the name of the operation to be executed and calls `openBinaryOperationDialog` and if this function returns a correct values input, proceeds to execute the `RIntermediary.operate` function passing the string `Product`.

## `operateDivision`
Receives a string named `operation` containing the name of the operation to be executed and calls `openBinaryOperationDialog` and if this function returns a correct values input, proceeds to execute the `RIntermediary.operate` function passing the string `Division`.