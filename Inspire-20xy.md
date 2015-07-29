# Inspire 20xy Overhaul #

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
  - the addition of [dependent types](#dependent-types) to model dynamically sized arrays
  - the integration of member functions into [struct types](#class-type) to eliminate the class-meta-information annotation
  - the combination of [recursive types constructs, structs and unions types](#unified-recursive-types)
  - the combination of ref/src/sink into a single, parameterized type to
    - avoid redundent overloads of ref-operators
    - to model const / volatile qualifiers
    - to model C++ references and r-value references
  - the unification of arrays and vectors
  - the addition of a virtual function type
  - the integration of a derived pointer type
- Expressions
  - the implicit creation of memory locations for lambda parameters 
  - the modification of the semantic of CallExpr to enable forwarding and returning non-POD objects
  - the implicit handling of object-life-cycles for full-expressions
  - the support of initializer expressions in lambdas modeling constructors
  - the addition of a dispatcher expression modeling a virtual function family
  - the addition of a function-to-ref-function converter
- Statements
  - the implicit handling of [object-life-cycles for initialization expressions in declaration statements](#object-life-cycles-in-declaration-statements)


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

In C++ member functions, including in particular constructors and destructors, are closely related to their associated type. In the IR, this link must not be lost. In particular it also needs to be preserved upon modifications of the class-type.

To this end, we are reshaping the struct type to enable the enumeration of member functions within the type node itself. The new struct type will contain the following fields:
- a name
- a list of base classes, each marked public/private and/or virtual
- a map of constructor types to constructor implementations for the referenced type
- a map of names/member function type pairs to corresponding lambda implementations, some marked virtual
- a list name/member function type pairs enumerating pure-virtual member functions
- a list of using clauses importing names from a base class into the namespace of the described class

This list is supposed to enlist all member functions of the corresponding class type present in the input program. It serves two purposes:
- provide a unique location for locating copy- or move-constructors to be implicitly invoked when passing arguments/results to/from functions and exception handlers
- provide implementations for public interfaces to be exposed to intercepted generic code (e.g. STL containers)

As a consequence, expressions and statements may be nested within types. Thus the sometimes for performance reasons exploited invariant of types only containing other types as sub-nodes becomes obsolete.


### Unified Recursive Types ###

The nesting of member functions within the corresponding struct type imposes the problem of referencing to the enclosing type within the nested function. Due to the pure tree structure of inspire, excluding cycles in the node structure, the a viable solution is the pattern utilized for modeling recursive types and functions. In particular, the recursive type approach already provides a concrete solution for this purpose.

However, since due to the introduction of member functions recursive type will become omnipresent within C++ applications -- every class type will be a recursive type -- recursive types, structs and unions are combined. Just like every lambda is a potential recursive lambda, every struct and union will become a potential recursive type.

The corresponding modifications include:
- the struct and union type nodes will be no longer types but supporting nodes
- the RecTypeBinding will be limited to struct and unions, not general types
- optional: recursive variables types become distinct type variable nodes

Consequently, what used to be the type
```
struct { x : int<4> }
```
will become
```
rec A . { A -> struct { x : int<4> } }
```
which might still be pretty printed in its old form (as are none-recursive lambda expressions).

The benefit of this modification is that within the context of any struct or union type there is a way of referencing the enclosing type.


## Expressions ##

### Let Expressions ###
To manage the short-term life cycle of objects within expressions -- in clang referenced to as *ExpressionWithCleanups* -- a new expression type is introduced. An expression of the shape
```
let x = expr1 in expr2 before expr3
```
binds a new variable `x` to the value obtained by the evaluation of `expr1` before `expr2` is evaluated. After the evaluation of `expr2`, `expr3` is evaluated and the binding of `x` is eliminated.
The value of the full expression is the value `expr2` is evaluated to.

The let binding is intended to be utilized to manage the life-cycle of objects. For instance, the C++ call
```
f(f(a));
```
where `a` is of a class type `A` and the function `f` of the type `A(A)` can be modeled by 
```
let t1 = f(a) in f(t1) 
f(f(a))
```
covering  
- adding let-expressions
- adding virtually dispatched functions
- modification of Lambda parameter types
- modification of CallExpr semantic
- modification of Lambdas to contain initializer expressions

## Statements ##


### Object Life Cycles in Declaration Statements ###

In the C++ code fragment 
```
struct S { int mi; const std::pair<int,int>& mp; };
S a { 1, {2,3} };           // the pair {2,3} lives until the end of the scope
S* p = new S{ 1, {2,3} };   // dangling reference
```
the declaration of `a` keeps the temporary pair object `{2,3}` alive until the end of the scope of `a`.


- adding let-statements
- removing declaration statements


## Inspire Library ##

- modification of ref type
- modification of array/vector types
- adding pointer type
- adding abstract operator turning functions into const references to functions