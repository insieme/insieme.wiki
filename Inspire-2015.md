# Inspire 2015 Overhaul #

Due to the past experience with Inspire, several modifications have been proposed to 
- to accurately model C/C++ semantic in INSPIRE
- ease the conversion from and to C/C++ in the frontend and backend

Those modifications have been mainly triggered by the issues

- [#29](https://github.com/insieme/insieme/issues/29) - outlining IR internal improvements
- [#42](https://github.com/insieme/insieme/issues/42) - modeling of errors
- [#83](https://github.com/insieme/insieme/issues/83) - type qualification  
- [#90](https://github.com/insieme/insieme/issues/90) - elimination of the class-meta-info concept
- the problem of modeling object C++ life-cycles in Inspire

and should provide solutions for all those issues.


## Overview ##

This 


## Type System ##

- add dependent types / array types
- class type with member functions


## Expressions ##

- adding let-expressions
- adding virtually dispatched functions
- modification of Lambda parameter types
- modification of CallExpr semantic
- modification of Lambdas to contain initializer expressions

## Statements ##

- adding let-statements
- removing declaration statements


## Inspire Library ##

- modification of ref type
- modification of array/vector types
- adding pointer type
- adding abstract operator turning functions into const references to functions