Visual basic supports arrays, ArrayLists, and Generic Lists.  In any but the most simple case will recommend using Generic lists as they provide much functionality without the limitations of regular arrays or type problems that come with ArrayLists.

All three hold lists contain values.  Arrays are generally a set size but you can re-size them.  ArrayLists and Generic list both provide much of the same functionality.  They both have functions to Add, Remove, and Search contents of the list and you never need to work about re-sizing.

The difference is ArrayLists can store multiple types while Generic lists will only contain one type.

For the most part normal arrays can be completely avoided.  Generally ArrayList can be avoided and a generic list can be used instead.  But if you need an array of multiple types an ArrayList works well.

To see the example code that goes along with lesson go [https://github.com/majorsilence/VB-Notes/blob/master/VbBook1/ArrayList/Application.vb](https://github.com/majorsilence/VB-Notes/blob/master/VbBook1/ArrayList/Application.vb) and see 
[https://github.com/majorsilence/VB-Notes/blob/master/VbBook1/GenericLists-Arrays/Application.vb](https://github.com/majorsilence/VB-Notes/blob/master/VbBook1/GenericLists-Arrays/Application.vb).

Note: Arrays and lists always start at position 0.  This means if there are 10 items in the list to access them you will go from 0 - 9.

```
0, 1, 2, 3, 4, 5, 6, 7, 8, 9
```


# ArrayList
Before using ArrayLists the the System.Collections namespace must be imported.
```vb.net
imports System.Collections
```

Do use an ArrayList you declare a new instance and then you can add variables.

The following examples declares an ArrayList named a and then adds a string, integer, char, and decimal value.  To add values to an ArrayList you use the Add method.  To remove values you use the Remove method.
```vb.net
Dim a As New ArrayList()
a.Add("A String")
a.Add(1)
a.Add("a"c)
a.Add(343.32D)
```

As you can see ArrayLists can be used with multiple types in the same list.  To access a value from a specific location you use the lists name and the location of the value you wish to retrieve.  For example if you want to see the value of the first position you would use a(0).

This example will display the value of a(0) and then display the value type of a(0).
```vb.net
System.Console.WriteLine("a(0) " & a(0).ToString)
System.Console.WriteLine("a(0) type " & a(0).GetType().ToString)
```
The type that will be printed from this is "System.String"

This example will display the value of a(1) and then display the value type of a(1).
```vb.net
System.Console.WriteLine("a(1) " & a(1).ToString)
System.Console.WriteLine("a(1) type " & a(1).GetType().ToString)
```
The type that will be printed from this is "System.Int32"

This example will display the value of a(2) and then display the value type of a(2)
```vb.net
System.Console.WriteLine("a(2) " & a(2).ToString)
System.Console.WriteLine("a(2) type " & a(2).GetType().ToString)
```
The type that will be printed from this is "System.Char"

This example will display the value of a(3) and then display the value type of a(3).
System.Console.WriteLine("a(3) " & a(3).ToString)
System.Console.WriteLine("a(3) type " & a(3).GetType().ToString)
The type that will be printed from this is "System.Decimal"

# Generic List


# Arrays