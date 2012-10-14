The variable types discussed in this lesson are tot really any more advanced the the last lesson.  I just wanted to split them into their own lesson.

To see the example code that goes along with lesson go to [https://github.com/majorsilence/VB-Notes/blob/master/VbBook1/AdvancedVariables/Application.vb](https://github.com/majorsilence/VB-Notes/blob/master/VbBook1/AdvancedVariables/Application.vb)

The four types that will be covered are:

* Char
* DateTime
* Double
* Object

# Chars
Chars are variables that can hold one character and only one character.  It can be any character available but only one character at a time.

To declare a char you do this.

```vb.net
Dim c As Char
```
This example creates a new variable of type Char named c.  It does not assign any value to c.  To assign a value to c you can do it like this.

```vb.net
c="A"c
```
Now the value of c is A.

```vb.net
c="~"c
```
Now the value of c is ~.

As is written above any character can be held in a char variable but only one character at a time.  Like any other variable type you can print the variable to the console using like this.

```vb.net
System.Console.WriteLine(c)
```

# DateTime
DateTime variables can hold a date and time value.  If you just want a date you can also use Date instead of DateTime.

To declare a DateTime you do this.

```vb.net
Dim t As DateTime
```
This example creates a new variable of type DateTime named t.  It does not assign any value to t.  To assign a value to t you can do it like this.

```vb.net
t=DateTime.Now
```
This assigns the current date and time to the variable t.

If you want to assign a specific date such as 01 may 2012, do it like this.

```vb.net
t=New DateTime(2012, 5, 1)
```
Now the date of t would now be 01 May 2012 with a time of 00:00:00.

If you want to print the date to the console you can use several of its functions to print in different formats.

```vb.net
System.Console.WriteLine(t.ToString)
System.Console.WriteLine(t.ToShortDateString)
```

There are several other functions that can be looked up and used but generally I find these are the two that I use most often.

# Doubles
Doubles are variables that hold numeric values with decimal places.  They are similar to the decimal variable type but are less accurate and accumulate rounding errors when calculations are performed.  See the lesson [Doubles are Bad - Financial Calculations](https://github.com/majorsilence/VB-Notes/wiki/Doubles-are-Bad) for more information on this. 

To declare a double you do this.

```vb.net
Dim d As Double
```
This example creates a new variable of type Double named d.  It does not assign any value to d.  To assign a value to d you can do it like this.

```vb.net
d=5.555567
```
Now the value of d is 5.555567.

```vb.net
d=2.1
```
Now the value of d is 2.1.

Like any other variable type you can print the variable to the console using like this.

```vb.net
System.Console.WriteLine(d)
```