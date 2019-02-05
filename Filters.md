In the `act` codebase, **filters** are modules that encapsulate some process that takes input from a file, returns output to a file, and (optionally) takes auxiliary input and output from elsewhere in `act`.  They take their name from [_The Art of Unix Programming_](http://www.catb.org/esr/writings/taoup/html/ch11s06.html).

Filter interfaces and constructors live in `Utils.Filter`, for the most part.
