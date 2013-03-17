Using visual basic you can perform any type of calculation that is needed.  The four types that will be covered here are:
* Addition ``` + ```
* Subtration ``` - ```
* Multiplication ``` * ```
* Division ``` / ```

To see the example code that goes along with lesson go [https://github.com/majorsilence/VB-Notes/tree/master/VbBook1/Calculations/Application.vb](https://github.com/majorsilence/VB-Notes/tree/master/VbBook1/Calculations/Application.vb)

This example is going to use the variable a which is an Integer.  For an example using decimals see the code example linked above.
```vb.net
Dim a As Integer = 2
System.Console.WriteLine("A is: " & a.ToString)
```

The first example will cover addition.  You can add a number like so
```
1 + 1
```
In visual basic we will add 2 to the integer a we declared above.  This will make the variable a equal 4.

```vb.net
a = (a + 2) ' Addition
System.Console.WriteLine("A + 2 is: " & a.ToString)
```

a = (a - 1) ' Subtraction
System.Console.WriteLine("A - 1 is: " & a.ToString)

a = (a * 3) ' Multiplication
System.Console.WriteLine("A * 3 is: " & a.ToString)

a = cint(a / 2) ' Division
System.Console.WriteLine("A / 2 is: " & a.ToString)
