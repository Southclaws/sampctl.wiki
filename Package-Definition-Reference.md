Pawn Packages are described with a JSON or YAML file with the following structure:

```json
{
    "contributors": ["array of people who contributed to this package"],
    "website": "forum topic, github page or standalone website",
    "entry": "entry point script for build (see below)",
    "output": "output amx for build (see below)",
    "dependencies": ["list of Dependencies (see below)"],
    "builds": ["list of Build Configurations (see below)"],
    "runtime": {"runtime configuration (see below)"},
    "resources": ["list of Resource objects (see below)"]
}
```

---

## `entry` and `output`

Entry describes the `.pwn` file required to compile this package and `output` describes where the compiled `.amx` file should go once it has been built.

These fields are required and there are two use cases for compiling a package:

### The package is a gamemode

In this case, you would usually have your Package Definition in the root of your server directory (next to `samp.json`/`samp.yaml` and the server binaries) then your `entry` would be `gamemodes/MyGamemodeScript.pwn`:

```json
{
    "entry": "gamemodes/MyGameModeScript.pwn",
    "output": "gamemodes/MyGameModeScript.amx"
}
```

### The package is a library

In this case, you don't compile the library directly so don't set the `.inc` as the `entry`. Instead, you would create a `tests.pwn` or similar and then include your library into that file for unit testing or in-game testing.

{
    "entry": "test.pwn",
    "output": "test.amx"
}

For more information on writing packages, see the [Packages](Packages) page.

---

## `dependencies`

This is where you list all the other packages that your script needs to compile.

**Important**: Dependencies *do not* need a `pawn.json`/`pawn.yaml` file in their repository to classify as a "Pawn Package" - it just helps a lot when sampctl is figuring out all the dependencies of a package.

A *"dependency"* is a `User/Repo` string and describes a GitHub repository. The SA:MP community has widely adopted GitHub as the location for uploading and maintaining gamemodes, includes and filterscripts so that's why sampctl uses it for package management.

Here is an example of a `dependencies` field for a simple package: (the `entry` and `output` fields, though required, have been ignored in this example)

```json
{
    "dependencies": [
        "Southclaws/samp-stdlib",
        "oscar-broman/md-sort",
    ]
}
```

This package depends on `samp-stdlib` maintained by `Southclaws` and the `md-sort` library maintained by `oscar-broman`.

`samp-stdlib` is a special library that almost all Packages will need to depend on. It's the "SA:MP Standard Library" and simply contains all the `.inc` files that ship with the server - this includes files like `a_samp.inc` etc. The repository is maintained by @Southclaws and will be updated for each SA:MP server release.

For more information on dependencies, please read the [Dependencies](Dependencies) page.

## `builds`

Builds allows complete customisation of builds for packages. By default, when you run `sampctl package build`, sampctl will choose some default settings based on the standards that the SA:MP community have adopted. This includes:

- Compiler version 3.10.4 by @Zeex
- Arguments: `-;+`, `-(+`, `-\+`, `-d3`, `-Z+`

The `builds` field is an array of Build Configurations which have the following structure:

```json
{
    "name": "the name of the build configuration",
    "version": "the compiler version to use - default is the latest release of Zeex/pawn",
    "workingDir": "the working directory - default is the same directory as the Package Definition file",
    "args": ["list of arguments such as -l, -a, -d3, etc"],
    "input": "input .pwn file - overrides the `entry` field of the Package Definition",
    "output": "output .amx file - overrides the `output` field of the Package Definition",
    "includes": ["list of additional include directories to be turned in to -i arguments"],
    "constants": {"list of constant definitions"}
}
```

The `name` field is used to identify the build config when using the `--build` flag in `sampctl package build`. If no `--build` is specified and a package defines multiple build configs, the first one is chosen.

If `args` is set, the default is completely ignored so if you just want to add arguments to the defaults, you must manually specify the defaults too.

`includes` is a list of *directories* not a list of *files*. Each item in this list translates directly to a `-i` flag being passed to the compiler. This is useful if you want to specify a custom dependency that is not available on GitHub but still include it via `#include <file>` instead of `#include "file"`.

`constants` allows you to pass compile-time constants. These are the same as adding `#define SOMETHING` to the top of your script. For example, you could have two builds, one that defines `MAX_PLAYERS` as 1000 and one that defines it as 10 just for development purposes which would speed up build times.