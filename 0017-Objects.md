A short description of how you can create your own type objects and save in a separate files and compile multiple files into an executable.

Something actually practically and not class Cat and Dog or other silliness.

Person → Employe → Salaried Employer, Contract Employee, Management Employee.  Member' derived from 'Person'. 'Employee' and 'Dependent' derived from 'Member' and so on. Actually 'Person' was just one of the classes that inherited from 'Entity'; 'Organization' was another.”

Nice Example:
TVChannel

Class Show
    Name
    Length
    Summary
    Rating

Class TvChannel
    Int ChannelNumber
    CurrentShow
    CurrentShowLength
    CurrentShowStartTime
    ListOf(Shows)