> Not the same as [[Go Methods]]

State the return type of a function. So after the first parenthesis (arguments) we must define the return types
```go
func simpleFunction() string {
	return "some string"
}

func calculateFutureValue(foo, flag float64) (float64, float64) {
	return foo, flag
}
```
### Another way to declare variables in a function
Instead of defining the 
```go
func calculateFutureValue() (float64, float64) {
	foo := 2.1
	flag := 3.1
	return foo, flag
}
```
Declare the variable names in the return parenthesis
```go
func calculateFutureValue() (foo float64, flag float64) {
	foo = 2.1
	flag = 3.1
	return foo, flag
}
```
# Functions as Values
Functions are **first class values**. This means that functions can be treated like any other value, such as an `int`, `string` or a `bool`.
> Functions can return functions as values
```go
package main

import "fmt"

type myFunctionType func(int) int

func main() {
	numbers := []int{1, 2, 3, 4}

	doubled := transformNumbers(&numbers, double) // adding double (a function) as a parameter

	fmt.Println(doubled)
}

// We have to specify the function type => myFunctionType
func transformNumbers(numbers *[]int, transform myFunctionType) []int {
	dNumbers := []int{}

	for _, val := range *numbers {
		dNumbers = append(dNumbers, transform(val))
	}

	return dNumbers
}

func double(number int) int {
	return number * 2
}

```