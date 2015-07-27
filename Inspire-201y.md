# Inspire 201y Overhaul #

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

This modification comprises a variety of major and minor modifications in Inspire as well as in the encoding of C/C++ constructs. The major modifications are:

- Type System
  - the addition of dependent types to model dynamically sized arrays
  - the integration of member functions into struct types to eliminate the class-meta-information annotation
  - the combination of recursive types constructs, structs and unions types
  - the combination of ref/src/sink into a single, parameterized type to
    - avoid redundent overloads of ref-operators
    - to model const / volatile qualifiers
    - to model C++ references and r-value references
  - the unification of arrays and vectors
  - the integration of a derived pointer type
- Expressions
  - the implicit creation of memory locations for lambda parameters 
  - the modification of the semantic of CallExpr to enable forwarding and returning non-POD objects
  - the support of initializer expressions in lambdas modeling constructors
  - the addition of a let-expression for managing object life-cycles
  - the addition of a function-to-ref-function converter
- Statements
  - the addition of a let-statement for managing object life-cycles
  - the elimination of declaration statements

The following sections cover those modifications in more detail.


## Type System ##

### Dependent Types ###
To model variable-sized structs, as supported by C11, imposes the support of a [dependent types](https://en.wikipedia.org/wiki/Dependent_type). For instance, in the code fragment
```
int x = f(...);
int a[x];
```
the type of `a` depends on the value of `x`. In C/C++ those dependent types can only be utilized in restricted contexts. However, those restrictions may be violated during the internal processing of e.g. OpenMP pragmas, raising the demand of a holistic, consistent support of those within Inspire.

The IR type for `a` in the example above will be similar to `ref<array<int<4>,v1>>` where `v1` is a integer variable representing the value of `x`. The given code fragment is converted to
```
ref<int<4>> v0 = f(...)
int<4> v1 = *v0;
ref<array<int<4>,v1>> a = ref.var(undefined(array<int<4>,v1>));
```
Thus, the array size is stored bound to a constant IR variable `v1` and utilized within the type of associated to `a`.


### Class Type ###
- class type with member functions


### Unified Recursive Types ###
- structs and unions are always defined in the context of a recursive type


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