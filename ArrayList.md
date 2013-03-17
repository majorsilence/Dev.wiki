Visual basic supports arrays, ArrayLists, and Generic Lists.  In any but the most simple case will recommend using Generic lists as they provide much functionality without the limitations of regular arrays or type problems that come with ArrayLists.

All three hold lists contain values.  Arrays are generally a set size but you can re-size them.  ArrayLists and Generic list both provide much of the same functionality.  They both have functions to Add, Remove, and Search contents of the list and you never need to work about re-sizing.

The difference is ArrayLists can store multiple types while Generic lists will only contain one type.

I will not be covering regular arrays.  If you want to see information on that I recommend reading the Microsoft [Arrays in Visual Basic](http://msdn.microsoft.com/en-ca/library/vstudio/wak0wfyt.aspx) documentation.

For the most part normal arrays can be completely avoided.  Generally ArrayList can be avoided and a generic list can be used instead.  But if you need an array of multiple types an ArrayList works well.

See:  [https://github.com/majorsilence/VB-Notes/blob/master/VbBook1/Chapter006/Application.vb](https://github.com/majorsilence/VB-Notes/blob/master/VbBook1/Chapter006/Application.vb)