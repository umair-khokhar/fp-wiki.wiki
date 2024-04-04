# Topological spaces
Topological spaces are spaces whose properties remain the same regardless of the transformation you apply to them (without tearing or gluing). They help us understand the fundamental properties and structure of spaces and the similarities or differences between them.

# Algebraic Topology
Algebraic topology is an application of algebra to solve topological problems and vice versa. It can help identify the solution to a complex problem by reducing it to the fundamental structure of the spaces involved.

# Category theory
Category theory is the study of structures (sets) and how similar and different they are. The categories have objects and morphisms.

Category theory is part of **algebraic topology**.

# Properties of categories
- A category is a set of objects.
- In category theory, **objects** of a category can be anything: sets, numbers, matrices, just to name a few.
-  A **morphism** can be defined only in the context of two objects from the category. Let us suppose that A and B are objects from a category C. Then a morphism is an arrow from A to B.

      - ```f: A -> B```

- The morphisms must compose. For example, suppose f: A → B is a morphism, and g: B → C is a morphism. Since we are in a category, there must exist a morphism h from A to C satisfying:

    - ```h(x) = g(f(x))```
            
         or
    - ```h = f o g```

  If the composition h does not exist, then what we were considering was not a category. In every category, morphisms must compose.

- There is one other property morphisms must have in order to have a category: for each object A in the category, there must exist a morphism idA: A → A with the property that for any morphism f: A → B and morphism g: A → B in the category, we have:

    - ```f o idA = f```

    - ```idB o g = g```



# Functors
A functor is a function from one category to another and that satisfies certain properties (see the properties below). `Some`, `List`, `Option` are some examples of functors


## Properties
Consider a function F from category C1 to category C2.
- F takes objects in C1 to objects in C2. (Just like List takes String to List[String].)

- F takes morphisms in C1 to morphisms in C2. This is trickier. Consider that the functor `List` takes a morphism `length` of `String` and spits an `Int`. The functor basically maps all `List[String]` (all `String` in a List) to `List[Int]` (A `List` with all `Int`).

```
const strings = ['abc', 'def', 'ijh'];
const lengths = strings.map(item => item.length);
```

- F(f o g) = F(f) o F(g) whenever the morphism domains and codomains of f and g line up (The **codomain** is the set of all possible values which can come out as a result but the range is the set of values which actually comes out.)

## Simpler definition of a Functor
A functor could have been called Mappable because it is simply a trait with a map method defined. When you see functor, think has a map method.

- They always have a map function.

- They can always be composed. For example

```
val listOfOptions = List(Some(8), None, Some(2))
```

### Endofunctors
Functors from the category to itself are endofunctors.


# Monoids
## Semigroups
A semigroup is a set with an associative operation on it. Associative property is where the grouping change produces the same result as long as order is same e.g.

```
a + (b + c) = (a + b) + c
```


## What are monoids?
If a semigroup has an identity element, which means an element e in the semigroup with the property that: e * x = x * e = x for all elements x in the semigroup, the semigroup is called a monoid.

### Example
Let `M` be the set of all nonnegative whole numbers. Along with the operation addition, this is a semigroup. But notice that 0 is in the set M. We know that if we add 0 to any nonnegative whole number on the left or right, you get the original whole number back.


# Monads
## Endomorphism
An endomorphism is a morphism from a category C to itself.

## Natural transformations
Let’s say we start with category C. Then we take all endofunctors from C to C (remember, functors from the category to itself are called endofunctors). We make a new category `End(C)` whose objects are all those endofunctors from C to C. The morphisms that exist between those endofunctors are natural transformations in category C.


## What are monads?
The trick is to bring in the concept of monoid again. Pick any endomorphism (or endofunctor) M in `End(C)`. It turns out that M can be given the structure of a monoid. So we have a monoid `(M, *, e)` in the category `End(C)`. We have a monoid in the category of endofunctors. This is a monad.

#### Simple definition
**What are Monads?**
Monads are a design pattern (or abstraction) in functional programming used to encapsulate values within a computational context, allowing for the safe and sequential application of functions to these values. Monads deal with issues like handling side effects, managing asynchronous operations, and chaining operations in a safe and predictable way.

There is a much simpler way of looking at monads. We just need two methods: `flatMap` and `unit`.












