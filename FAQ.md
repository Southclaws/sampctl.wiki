This is a collection of common pitfalls encountered while using sampctl. Hopefully this document remains small as weird UX issues should be fixed in the tool itself. However, some things can't be fixed with code and are just a side effect of learning a new tool. Hopefully this document will help you get up and running with sampctl with no more questions!

## `fatal error 100: cannot read from file: "a_samp`

So sampctl downloads and installs its own Pawn compiler (Zeex version) into `~/.samp/pawn/<version>` it does not have its own includes because the **compiler** and the **SA:MP includes** are _separate_ things that do not depend on each other. Compilers are released on a completely separate cycle to SA:MP versions (and, in-turn, SA:MP includes).

To resolve this, I created a _Pawn package_ for the SA:MP includes which is treated like any other package. It's named samp-stdlib (SA:MP standard library) and can be found [here](https://github.com/Southclaws/samp-stdlib).

In order to to make your build work, you must add it as a dependency to your `pawn.json` file:

```json
{
    "entry": "gamemodes/my_gamemode.pwn",
    "output": "gamemodes/my_gamemode.amx",
    "dependencies": [
        "Southclaws/samp-stdlib"
    ]
}
```

It also has version tags so for example, 0.3.8 comes out and you might still use 0.3.7, you must specify the **SA:MP server version** as the version tag:

```json
{
    "entry": "gamemodes/my_gamemode.pwn",
    "output": "gamemodes/my_gamemode.amx",
    "dependencies": [
        "Southclaws/samp-stdlib:0.3.7-R2-2-1"
    ]
}
```
