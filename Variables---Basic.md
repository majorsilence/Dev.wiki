Variables are the basic working blocks in code.  You use variables to hold values.  There are several different variable types but in this lesson we will cover only four of them.

To see the example code that goes along with lesson go to [https://github.com/majorsilence/VB-Notes/blob/master/VbBook1/BasicVariables/Application.vb](https://github.com/majorsilence/VB-Notes/blob/master/VbBook1/BasicVariables/Application.vb).

To declare a variable you use the language keyword "Dim" used with a name and "As".  So if you want a string called "Hello World" named TestVariable you would declare it like this.

```vb.net
Dim TestVariable As String = "Hello World"
```

This example declares a variable and assigns a value at the same time.  However you can declare a variable without assigning value.  The value can always be assigned later.  A good general rule is only declare a variable when it is ready to be used (assigned) when possible.

* Integer - are like whole numbers but can contain negatives
* String - contain multiple characters
* Decimal - numbers with decimals
* Boolean - is true or false

# Integers
Integers are like whole numbers but can contain negatives.  So they have negatives, zero, or positives.

For example -5, -4, -3, -2, -1, 0, 1, 2, 3, 4, 5 are all integer values.  

To declare an integer you can do this.

```vb.net
Dim i As Integer
```
This example creates a new variable of type Integer name i.  It does not assign any value to i.  To assign a value to i you can do it like this.

```vb.net
i=1
```
Now the value of i is 1.

```vb.net
i=2
```
Now the value of i is 2.

# Strings
Strings can hold any value.  They can have letters, numbers, special characters.  They can be long or short

To declare a string you can do this.

```vb.net
Dim s As String
```
This example creates an empty string called s.  This string has no value

To assign the value "hello world" to the variable s we would do.
'''vb.net
s = "hello world"
'''

The value of the variable can be reassigned at any time so if we want to change the value to "purple monkey dishwasher" just do the same as above put with the new string.

```vb.net
s = "purple monkey dishwasher"
```

If we want to see the value of a variable printed to the console we can write.
```vb.net
System.Console.WriteLine("The value of s is: " & s)
```

## StringBuilder