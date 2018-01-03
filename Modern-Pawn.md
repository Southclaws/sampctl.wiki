This document is a brief overview of good practices to keep in mind while writing Pawn.

Pawn the language evolved in the SA:MP community, and the introduction of [Packages](Packages), dependency management and instant running of code with sampctl has made some interesting patterns possible.

Because of how Pawn Packages have changed the way I personally write and think about Pawn code, I'm referring to the style defined here as "Modern Pawn".

## Libraries

When writing a library, always assume the user has no other packages installed. This forces you to `#include` everything you need into your library. And yes, even `a_samp`. This means that people reading your code can quickly see what includes you're using. If you include something and it's not in your Package definition file, or vice versa, you know something is wrong with your dependencies.

This is why having an `entry` defined is so important, even if it contains no runnable code it serves as proof that your code at least compiles.

A bare-bones entry script can look like this:

```pawn
#include "my-library.inc"

main() {}
```

However, be aware of the effects not using functions - if a function is never called, it's never compiled. This means functions can contain errors and you might not catch them. This is why it's good to write some form of test - even if it's not a unit test, simply calling each of your library's functions once is good enough.
