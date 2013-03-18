Loops are used when you want to repeat some code n number of times.  It can be as simple as printing text to the console multiple times or prompting a user for multiple values. 

To see the example code that goes along with lesson go to https://github.com/majorsilence/VB-Notes/blob/master/VbBook1/ForLoops/Application.vb.

The following example will print the numbers 0 - 100.  
```vb.net
For a As Integer = 0 To 100
    System.Console.WriteLine("Loop Count: " & a.ToString)
Next
```

If we wanted to print from 1 - 100 you would do:
```
For a As Integer = 1 To 100
    System.Console.WriteLine("Loop Count: " & a.ToString)
Next
```

Remember everything always starts from 0 so if you wanted to loop 100 times you should do:
```vb.net
For a As Integer = 0 To 99
    System.Console.WriteLine("Loop Count: " & a.ToString)
Next
```
