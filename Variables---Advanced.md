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