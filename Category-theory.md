# Category theory
Category theory is the study of structures (sets) and how similar and different they are. The categories have objects and morephisms

# Properties of categories
- In category theory, **objects** can be anything: sets, numbers, matrices, just to name a few.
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
A functor is a function from one category to another and that satisfies certain properties (see the properties below).
## 





