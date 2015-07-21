# C/C++ Type to IR Type Conversions
The purpose of this page is to standardize and document the way C/C++ types are converted into IR types and vice versa. It is based on the discussion started by issue [#42](../issues/42) type conversions.


## Primitive Types

C type | IR 1.4 type | IR 1.5 type
----|----|----
`bool` | `bool` | `bool`
`char` | `char` | `char`
`byte` | `int<1>` | `int<1>`
`signed byte` | `uint<1>` | `uint<1>`
`short` | `int<2>` | `int<2>`
`signed short` | `uint<2>` | `uint<2>`
`int` | `int<4>` | `int<4>`
`signed int` | `uint<4>` | `uint<4>`
`long` | `int<8>` | `int<8>`
`signed long` | `uint<8>` | `uint<8>`
`float` | `real<4>` | `real<4>`
`double` | `real<8>` | `real<8>`


## Mutable Memory - References

The type of a reference to a mutable memory location is in general a generic ref-type `ref<'a>` where `'a` is substituted by the type of value stored in the referenced memory location.

In INSPIRE 1.4 there has been a distinction between general references `ref<'a>`, immutable read-only sources `src<'a>`, and write-only `sink<'a>`. In the upcoming INSPIRE 1.5 the traits are becoming additional parameters of a single abstract `ref` type. The general pattern is given by:

```
ref<'a,'r,'w,'v>
```
where `'a` is the element type stored in the addressed memory location, `'r` is `+` if the memory location is readable, `-` if not. Similar, `'w` marks the reference location as being writable or not, and `'v` marks a memory location as being volatile -- those not to be considered exclusively accessed by a single thread.

For instance, the type
```
ref<int<4>,+,+,->
```
is the type of a value referencing a read/writeable memory location storing a value of type `int<4>` that is considered to be exclusively accessed by a single thread.


C r-value type | IR 1.4 type | IR 1.5 type
----|----|----
`T` | `ref<T>` | `ref<T,+,+,->`
`const T` | `src<T>` | `ref<T,+,-,->`
`mutable T` | `ref<T>` | `ref<T,+,+,->`
`volatile T` | `ref<T>` | `ref<T,+,+,+>`

For IR 1.5 we use `ref<T>` as an abbreviation for `ref<T,x,y,z>` where the actual value of the parameters x, y, and z are not relevant.

## C Arrays and Pointer Types

C/C++ utilizes a set of implicit conversions between arrays and pointers to simplify (or confuse) the life of software developers. In INSPIRE, those two concepts are separated. 

* Arrays are a pattern to organize data (value constructors). They represent a homogeneous list of elements. 
* References, as described above, are utilized for dealing with addressing issues

However, to facilitate pointer operations, a derived type and set of operators are defined. Definitions for arrays, vectors and pointers are as follows:

An array is a value of type
```
array<T>
```
where `T` is the type of the individual elements. The size of the array is determined with the value initialization during runtime and can not be altered afterwards. Arrays for which the size can be determined during compile time have the type
```
vector<T,s>
```
where `T` is the type of the individual elements and `s` is the number of elements in the vector. For instance,
```
array<int<4>>
```
is an array of integers which's size is determined in the initialization during runtime, while 
```
vector<int<4>,10>
```
is an array of 10 integers. Both, arrays and vectors have full value semantic in the IR. Thus, values can be passed as arguments and assigned. However, the C backend will not support value semantic for arrays of statically unknown size (to be implemented if required).

The following list of variable declarations demonstrates the proper usage:


C variable declaration | IR type
----|----
`int a[15]` | `ref<vector<int<4>,15>> a = ref.var(vector<int<4>,15>)`
`int a[12][15]` | `ref<vector<vector<int<4>,15>,12>> a = ref.var(...)`
`int a[20][12][15]` | `ref<vector<vector<vector<int<4>,15>,12>,20>> a = ref.var(...)`
`int a[s]` | `int<4> _s = s; ref<array<int<4>>> a = ref.var(array.create(int<4>,_s));`
`int a[s][t]` | ???
`int a[s][t][u]` | ???
`int a[s][15]` | `int<4> _s = s; ref<array<vector<int<4>,15>>> a = ref.var(array.create(vector<int<4>,15>,_s)`
`int a[15][s]` | `int<4> _s = s; ref<vector<array<int<4>>,15>> a = ref.var(array.create(vector<int<4>,15>,_s)`


`int a[s][s+1]` | `ref<array<int<4>,2>> a = ref.var(array.create(int<4>,vector.init([s,s+1])))`
`int a[s][s+1][s+2]` | `ref<array<int<4>,3>> a = ref.var(array.create(int<4>,vector.init([s,s+1,s+2])))`
`int(*a)[][s]` | `ref<array<int<4>,2>> a = ref.var(ref.null())`
`int(*a)[][s][s+1]` | `ref<array<int<4>,3>> a = ref.var(ref.null())`
`int(*a)[][s][s+1][s+2]` | `ref<array<int<4>,4>> a = ref.var(ref.null())`
`int a [n][10]`| `??? `
`int a [10][n]` |` ??? `

C variable declaration | IR type
----|----
`int*a` | `ptr<int<4>> a = ref.var(ref.null());`
`int(*a)[15]` | `ptr<vector<int<4>,15>> a = ref.var(ref.null())`
`int(*a)[12][15]` | `ptr<vector<vector<int<4>,15>,12>> a = ref.var(ref.null())`
`int(*a)[20][12][15]` | `ptr<vector<vector<vector<int<4>,15>,12>,20>> a = ref.var(ref.null())`
`int(*a)[]` | `ptr<array<int<4>,1>> a = ref.var(ref.null())`
`int(*a)[][15]` | `ptr<array<vector<int<4>,15>,1>> a = ref.var(ref.null())`
`int(*a)[][12][15]` | `ptr<array<vector<vector<int<4>,15>,12>,1>> a = ref.var(ref.null())`


## Reference Types

 