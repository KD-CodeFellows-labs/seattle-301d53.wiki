**Read**

- [Functional Programming Concepts](https://medium.com/the-renaissance-developer/concepts-of-functional-programming-in-javascript-6bc84220d2aa)

A Functional Programming concepts rely on Immutable data and Pure functions.

A pure functions return the same result for the same set of parameters.  In general this means no use of global variables or objects, random number generation, and using external files.  Also pure functions have no observable side effects, meaning they do not modify global variables or objects.  Pure functions are easier to test.

Immutability means that data is not changed in place but the data is copied and altered.

> pure functions + immutable data = referential transparency


- [Refactoring Javascript for Readability](https://dev.to/healeycodes/refactoring-javascript-for-performance-and-readability-with-examples-1hec)

**Strategies for refactoring code**
- Return early from functions:
- Cache variables so functions can be read like sentences:
- Check for Web APIs before implementing your own functionality:

> It's important to get your code right the first time because in many businesses there isn't much value in refactoring. Or at least, it's hard to convince stakeholders that eventually uncared for codebases will grind productivity to a halt.

**Skim**

- [Promise.all()](https://javascript.info/promise-api)