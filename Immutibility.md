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