# C/C++ Type to IR Type Conversions
The purpose of this page is to standardize and document the way C/C++ types are converted into IR types and vice versa. It is based on the discussion started by issue [#42](../issues/42) type conversions.


## Primitive Types

C type | IR type
----|----
`bool` | `bool`
`char` | `char`
`short` | `int<2>`
`int` | `int<4>`
`long` | `int<8>`
`float` | `real<4>`
`double` | `real<8>`



## Type Modifiers

C r-value type | IR
----|----
`T` | `ref<T>`
`const T` | `src<T>`
`mutable T` | `ref<T>`
`volatile T` | `ref<T>`


## C Arrays and Pointers Types

C variable declaration | IR
----|----
`int a[15]` | `ref<vector<int<4>,15>> a = ref.var(vector<int<4>,15>>)`
`int a[12][15]` | `ref<vector<vector<int<4>,15>,12>> a = ref.var(vector<vector<int<4>,15>,12>)`
`int a[20][12][15]` | `ref<vector<vector<vector<int<4>,15>,12>,20>> a = ref.var(vector<vector<vector<int<4>,15>,12>,20>)`
`int*a` | `ptr<int<4>> a = ref.var(ref.null());`
`int(*a)[15]` | `ptr<vector<int<4>,15>> a = ref.var(ref.null())`
`int(*a)[12][15]` | `ptr<vector<vector<int<4>,15>,12>> a = ref.var(ref.null())`
`int(*a)[20][12][15]` | `ptr<vector<vector<vector<int<4>,15>,12>,20>> a = ref.var(ref.null())`
`int(*a)[]` | `ptr<array<int<4>,1>> a = ref.var(ref.null())`
`int(*a)[][15]` | `ptr<array<vector<int<4>,15>,1>> a = ref.var(ref.null())`
`int(*a)[][12][15]` | `ptr<array<vector<vector<int<4>,15>,12>,1>> a = ref.var(ref.null())`
`int a[s]` | `ref<array<int<4>,1>> a = ref.var(array.create(int<4>,vector.init([2])))`
`int a[s][s+1]` | `ref<array<int<4>,2>> a = ref.var(array.create(int<4>,vector.init([s,s+1])))`
`int a[s][s+1][s+2]` | `ref<array<int<4>,3>> a = ref.var(array.create(int<4>,vector.init([s,s+1,s+2])))`
`int(*a)[][s]` | `ref<array<int<4>,2>> a = ref.var(ref.null())`
`int(*a)[][s][s+1]` | `ref<array<int<4>,3>> a = ref.var(ref.null())`
`int(*a)[][s][s+1][s+2]` | `ref<array<int<4>,4>> a = ref.var(ref.null())`
`int a [n][10]`| `??? `
`int a [10][n]` |` ??? `

## Reverence Types

 