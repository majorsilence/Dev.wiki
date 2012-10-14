This lesson will be providing a basic overview of getting input from a user from the console.

To see the example code that goes along with lesson go to [https://github.com/majorsilence/VB-Notes/blob/master/VbBook1/UserInput/Application.vb](https://github.com/majorsilence/VB-Notes/blob/master/VbBook1/UserInput/Application.vb).

To read input from the console use System.Console.ReadLine() to retrieve all entered data until the Enter key is pressed.  Alternatively to retrieve only one character use System.Console.Read().

To read a string do this.
```vb.net
Dim s As String = Console.ReadLine()
```
This example will read all input until the user presses the Enter key.

If you want to read a differnt type such as as Integer or Decimal you will need to cast the value that is read.  To cast from one basic type to another in visual basic there are several helper functions.

* CDec - cast to decimal
* CDbl - cast to double
* CInt - cast to integer
* CDate - cast to date
* [CType](http://msdn.microsoft.com/en-us/library/4x2877xb(v=vs.100).aspx)(value, type) - convert any value to any support type
* [DirectCast](http://msdn.microsoft.com/en-us/library/7k6y2h6x(v=vs.100).aspx)(value, type) - convert any value to any supported type

Read the provided links on CType and DirectCast for the differences between the two.
 
With the input is shown casting.  Casting is converting one variable/data type to another.  If a cast is attempted on value that cannot be converted a runtime exception is thrown causing the program to crash.