# The jLang wiki

***

## Syntax
* `import`: Works like C's `#include` directive
* `extern`: Define's prototype for external function
* `func` : Keyword to denote function prototype
    * ex: `func main() -> int` defines function `main`, returns and integer
* `kernel` : Keyword to denote GPU kernel prototype
    * ex: `kernel reduce() <- (1,100)` defines a GPU kernel of 1 block of 100 threads
* `for i=0,10` : Similar to Fortran's `do` loop. Always increments up.
* `if i<10` : Executes following block if condition (`i<10` for example) evaluates to be true
* `{...}` : Denotes a block of code. Must follow a function definition, for loop, or if statement
* `int name` : Creates a new variable called `name` of type `int`
* `char` `double` `string` : Other available types. 
* `int^` `double^` `char^` : Pointer types. I.E. hold a memory address

## Operators
* `+` `-` `/` `*` and `%` : Work the same way as in C
* `!` : Evaluates to true if the following expression evaluates to false (Like C)
* `^variable` : Gets the address of `variable`. Similar to C's `&`
* `@ptr` : The dereference operator. Gets the value stored at `ptr`

## Casting
* Casting is done implicitly by creating a new variable of the destination type and assigning the variable to be cast to it 
```
int a = 4
double b
b = a       #Casts "a" to a double
```
* Casting can only be done from `double`->`int` or from `int`->`double`

## Arrays
* Arrays can be allocated only on the stack at this point. To allocate an array of 10 `int`s use: `int[10] array`
* The `[]` indexing operator will return the POINTER to the value at that index NOT the value. In order to access the value, the dereference operator must be used `@array[i]`
* All array variables/accesses are pointers and must be specifically dereferenced. This is so that there is no unintentional copying/duplicating of arrays, for instance when passing an array to a function. This will cut down on the amount of memory used in an application.
* To get a pointer to the array itself, use: `array[]` or `array[0]` which will return a pointer of the appropriate type (for instance `int^`). The first option is provided as a shorthand/more readable option.

## Notes:
* A function must return a value. The return value is whatever the last line of the function evaluates to and must match the specified type
* `string` is NOT a c-string where the last character is a null character `\0`. `string` is a p-string where the first byte of the array is the size of the string
* Pointer arithmetic is possible and simplified. For every increment or deincrement of the pointer variable, it will move the pointer according to the size of the type (`int`: 32 bits, `double`: 64 bits, `char` 8 bits). It is also possible to do pointer arithmetic by using the index operator:
```
int[10] array
array[3] = 42
printf("%d",@array[3])
int^ ptr = arr[]
printf("%d",@ptr[3])
```
This will give the result:
```
42
42
```
## Coming soon...
* Lambda Expressions
* Objects using the `class` keyword
* A full port of the MPI library!
* Meta-Variables. Used to define either command-line arguments in the source so that compiling the code is as easy as launching `jlangc source.jl` or they can be reassigned a value from the commandline when compiling (think `config const` from Chapel)
* A more robust standard library
* Safe pointers
* Implicit/automatic acceleration/parallelization of functions/loops/etc/