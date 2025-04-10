---
tags:
  - cs/programming
---
Statically and Strongly Typed
Compiled (Fast)
Built In Concurrency
Garbage Collection

Go modules - (libraries)
Go packages (dir where collection of go files) : filesystem storage of go module

#### Data Types
- Runes
- Strings
- Pointers
- Int
- Bool
- Float

### Variables
- postfix type syntax

Go gives a warning for unused variables

#### Collections
1. Arrays
2. Slices - does not have to declare size (unlike arrays), only type.
3. Map - key value pairs

Functions
1. Variadic Functions - accepts variable no. of arguments 
	- creates a `[]type` for all arguments passed to the function
2. Closures - anonymous / inline functions
	- allow functions to capture and retain access to variables from their surrounding scope, even after the outer function has returned.
	- modular code
	- maintains state across function calls
	- avoid global variables by keeping state local
	- **Characteristics**
		- An outer function that defines variables.  
		- An inner function that accesses those variables.  
		- The outer function returns the inner function, preserving its state.
Runes & Strings
1. Rune : an integer that represents a Unicode code point. equivalent to character in other languages.
	- type is int32
	- designed to support UTF-8 unlike other langauges' char
	- values enclosed in `''` are rune literals.
2. String: read only slice of bytes, containers of text encoded in UTF-8. 
	- stored as`[]byte` , raw bytes for unicode characters (which can be multibyte).
	- can be stored as UTF-8 characters using `[]runes`.

Range
- Gives idx, val for array, slice.
- Gives key, val or only key for map
- Gives Unicode starting byte index of rune, rune for strings

Structs
- typed collection of fields
- Omitted fields will be zero-valued.
- idiomatic to encapsulate struct instance creation in constructor functions
- can access struct fileds with a dot, structs are mutable.

### Code Ref

```sh title:"Package Manager"
#COMPILES go file into binary, can be run as a normal executable
go build $file
./$file
#RUNS go file
go run $file
```


```go title:"Basic Syntax"
//PACKAGE DECLARATION: special declaration that tells compiler to look for entrypoint "main" in the file
package main

//IMPORT PACKAGES
import "fmt" 

func main() {
//PRINT to stdout
fmt.Println("Hello")
//VARIABLES -> can use type inference (do not have to declare type)
//declaration
var a int
//declaration and initialization
var a int, b string = 89, "String"
//shorthand for var when type inference
c := "Noice"

//CONSTANTS
//declaration and initialization
const d string = "constant"
//untyped constants - compile time evaluation, arbitrary precision (does not have size limit and will not overflow within reasonable size)
//precision is lost only when assigned to a typed var
const a = 1_000_000_000_000_000_000_000 // 10^21
const b = a * a // 10^42 (still a constant)

//FOR LOOP
for i:=0; i <= 3; i++ {}
//with range
for i:= range 3 {}
//WHILE true
for {}

//IF-ELSE -> can also have var initialization stmt before condition. Any variables declared in this statement are available in the current and all subsequent branches.
if (num := 9; num < 0) {
	fmt.Println(num, "is negative")
} else if (num < 10) {
	fmt.Println(num, "has 1 digit")
} else {
	fmt.Println(num, "has multiple digits")
}

//SWITCH
//case can have multiple conditions using comma separation
//can use switch with empty expression as if/else.
switch time.Now().Weekday() {
    case time.Saturday, time.Sunday:
        fmt.Println("It's the weekend")
    default:
        fmt.Println("It's a weekday")
    }
//can use switch for type comparison
whatAmI := func(i interface{}) {
    switch t := i.(type) {
    case bool:
        fmt.Println("I'm a bool")
    case int:
        fmt.Println("I'm an int")
    default:
        fmt.Printf("Don't know type %T\n", t)
    }
}

//ARRAYS
//declaration and initialization
var a [5]int
b = [5]int{1,2,3,4,5}
//can do length inference and insert element at a particular index
b := [...]int{1,2,3:100,4,5}
//methods
a[4] = 100 //set
fmt.Println(a[4]) //get
len(a) //length of array
//2d
twoD := [2][3]int {{1,2,3},{9,4,1}}
}

//SLICES
//declaration and initialization
var s []string //length remains 0
s := make([]string, 3, 5) //set length & capacity, default capacity = length
//methods
len(s) //length of slice
s[0] = "s" //set
s[0] //get
s = append(s, "l") //append, need to store the return value
func_name(s...) //unpack a slice
//copy
c = make([]string, len(s))
copy(c,s)
slices.Equal(c,s) //comparison
//2d slice, length of inner slices can vary amongst themselves
twoDS := make([][]int, 3)

//MAPS
//declaration and initialization
m := make(map[string]int)
n := map[string]int{"foo": 1, "bar": 2}
//methods
m["k1"] = 7 //set
v1 = m["k1"] //get, if key doesn't exist, return zero value of type
len(m) //no. of key value pairs
delete(m, "k2") //delete key value pair
clear(m) //delete all key value pairs
_, prs := m["k2"] //try-catch
maps.Equal(m,n)

//FUNCTION
//args, if same type can write at once, return type
// can also return multiple values
func op(a, b int) (int, int) {
	return (a + b, a - b)
}
//variadic -> variable args 
func sum(nums ...any) {
	for _, num := range nums {
		fmt.Println(num)
	}
}
//closure -> maintain variable state across calls
func intSeq() func() int {
    i := 0
    return func() int {
        i++
        return i
    }
}
nextInt = intSeq()
nextInt() // 1
nextInt() // 2
nextInt() // 3
newNextInt = intSeq()
newNextInt() // 1
nextInt() // 4

//RANGE
for i,num := range nums {}
kvs := map[string]string{"a": "apple", "b": "banana"}
for k,v := range kvs {}
for i,c := range "go" {} //gives unicode code points 0 103 \n 1 111

//STRINGS
const s = "hello"
//raw bytes are not the same as rune representation
len(s) != utf8.RuneCountInString(s)
//returns string start and byte index for rune
start, width = utf8.DecodeRuneInString(s[1:])

//POINTERS
func zeroptr(ival *int){
	*ival = 0 //dereference
}
//get memory address
i := 1
zeroptr(&i)
fmt.Println("%d is at %p",i,&i)

//STRUCTS
type Person struct {
    name string
    age  int
}
//constructor
func newPerson(name string) *Person {
    var p Person = Person{name: name} // Explicit struct declaration
    p.age = 42
    return &p // Return pointer to struct
}
//how to use
var p1 Person = Person{"Bob", 20} // Storing actual struct
var p2 *Person = newPerson("Alice") // Storing pointer to struct
fmt.Println(*p2) // Dereferencing pointer to print struct
}
//struct with single instance (anonymous struct)
dog := struct {
    name   string
    isGood bool
}{
    "Rex",
    true,
}
}
```










