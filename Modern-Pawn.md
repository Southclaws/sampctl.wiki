This document is a brief overview of good practices to keep in mind while writing Pawn.

Pawn the language evolved in the SA:MP community, and the introduction of [Packages](Packages), dependency management and instant running of code with sampctl has made some interesting patterns possible.

Because of how Pawn Packages have changed the way I personally write and think about Pawn code, I'm referring to the style defined here as "Modern Pawn".

## Overview

When writing a library, always assume the user has no other packages installed. This forces you to `#include` everything you need into your library. And yes, even `a_samp`. This means that people reading your code can quickly see what includes you're using. If you include something and it's not in your Package definition file, or vice versa, you know something is wrong with your dependencies.

## Examples

Examples are the best teacher, check out these repositories for good habits:

- https://github.com/RIDE-2DAY/TrafficLights - defines a pawn.json and calls each function once in `test.pwn`
- https://github.com/Southclaws/samp-ini - fully unit tested, every exported function is checked

## Entry Scripts

This is why having an `entry` defined is so important, even if it contains no runnable code it serves as proof that your code at least compiles.

A bare-bones entry script can look like this:

```pawn
#include "my-library.inc"

main() {}
```

However, be aware of the effects not using functions - if a function is never called, it's never compiled. This means functions can contain errors and you might not catch them. This is why it's good to write some form of test - even if it's not a unit test, simply calling each of your library's functions once is good enough. [(Example)](https://github.com/RIDE-2DAY/TrafficLights/blob/master/test.pwn)

## Readme

Your readme is your library's primary source of documentation. If you want a template, [check this](https://github.com/Southclaws/pawn-package-template/blob/master/README.md) or use `sampctl package init` to bootstrap a new package and generate a readme file.

In short, your readme should contain:

- at least some description of what your library does
- installation instructions - usually as simple as `sampctl package install <username>/<project>`
- documentation for functions, or if the code has comments, direct users there
- what `sampctl package run` does - run unit tests or prompt user to connect as a player

## Tests

So if you're writing a library, in any languages, you should write tests of some sort. Unit tests are good for some libraries but often you need to test things that require player interactions.

sampctl allows a user to run some code you write *instantly*, no server setup and no copying of files - all they need to do is execute `sampctl package run --forceBuild --forceEnsure` in a directory containing your package. This is probably one of the most powerful tools sampctl provides.

This means your tests can also be a demo of your library. Written a tree-chopping library? Great! Make your test code spawn the player in a forest with some trees and a chainsaw and let the player cut down a tree. This can be your own test code while developing the library *and* it can serve as a demonstration for users.

Use `sampctl package init` to automatically generate an entry point or define one yourself, check out the [Package documentation](Package-Definition-Reference) for details.

## Public Repositories

It doesn't matter what you name your repositories, but if like me you have non-SA:MP related projects it's good to prefix your Pawn packages with `pawn-` or `samp-` and keep everything lowercase, hyphenated: `samp-ini`, `samp-logger`, `samp-object-loader` etc.

## Versioning

sampctl encourages the use of [semantic versioning](http://semver.org) as it allows logical greater-than/less-than checks against version constraints in dependencies lists.

git tags are how you version code. You can make use of the GitHub releases feature to create tags easily through the web interface.
