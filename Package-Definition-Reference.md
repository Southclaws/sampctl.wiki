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

## 