This is an overview of how sampctl invokes the compiler and how this works with packages.

## How Includes Work

First, I should clarify how includes actually work in the Pawn language. They work in the same way that the C compilers do - there are quote includes and angle-bracket includes:

```c
#include "file.inc"
#include <file>
```

Quote-includes take the string enclosed in the quotes as a path relative to the file that contains the directive. This means you can include a file in a subdirectory with `#include "subdir/file.inc"`.

Angle-bracket-includes work differently, they take the path enclosed in the angle brackets and search through a list of directories for files matching the path relative to each directory. These directories will be referred to as "include paths".

Using the compiler distributed with the SA:MP server package, it has a single pre-defined include path: `./includes/` relative to the `pawncc` location. That's why `a_samp.inc` and all your other include files are located in `pawno/include`.

As far as I know, the modified compiler by Zeex doesn't include any hard-coded include paths.

You can read more about include paths and some of the more obscure quirks in the [YSI include guard documentation](https://github.com/Misiur/YSI-Includes/wiki/Include-Guards).

## Include Paths

When invoking the compiler, you can pass the flag `-i` to specify an additional include path - you can do this as many times as you want and add (as far as I know) infinite include paths.

If you add 3 directories via this flag, this means that angle-bracket-includes have 3 more directories to search for includes.

For example, given a file `gm.pwn`:

```pawn
#include <anticheat>
```

Given the following directory structure:

```
/
├── afk
│   └── afk.inc
├── anticheat
│   └── anticheat.inc
└── velocity
    └── velocity.inc
```

Here we have three directories located at `/` (disk root) each with an include file inside.

If we invoke the compiler like this:

```bash
pawncc gm.pwn
```

We could get a `fatal error 100: cannot read from file: "anticheat"` because the compiler does not know where `anticheat.inc` is located.

So, to overcome this, the `-i` flag is used to specify a directory where `.inc` files reside:

```bash
pawncc -i /anticheat gm.pwn
```

Which now compiles correctly (given the contents of the files is all valid Pawn code!)

## `sampctl package build`

...