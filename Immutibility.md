# Immutibility using recursion and tail recursion
Use recursion and tail recursion for immutability.


# Simplification using fold/reduce with monoids
We can use monoids with functors reduce methods to simplify. For example

```
const monoid = {
 sum: function(a, b) {
  return a + b;
 },
 identity: 0
}

const arr = [1,2,3,4,5];

const sum = arr.reduce(monoid.sum, monoid.identity);

```


# Immutibility using Higher order functions
The goal is to maximize both legibility and concision.Higher order functions can make this happen. Think of the function `map` which is a higher order function because it accepts a function as an argument. Let's say you want to create a square of the functor `Array` (Every functor and a monad has a `map` function, remember a monad is a functor?)