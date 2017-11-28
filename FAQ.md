This is a collection of common pitfalls encountered while using sampctl. Hopefully this document remains small as weird UX issues should be fixed in the tool itself. However, some things can't be fixed with code and are just a side effect of learning a new tool. Hopefully this document will help you get up and running with sampctl with no more questions!

## Common `sampctl package build` Errors

---

### `fatal error 100: cannot read from file: "a_samp"`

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

---

### `fatal error 100: cannot read from file` with plugins such as crashdetect and YSF

Some libraries (especially plugins) often store their .inc files in a subdirectory. For example, check the [Zeex/samp-plugin-crashdetect](https://github.com/Zeex/samp-plugin-crashdetect) repository, the .inc file is actually in the [`./includes/`](https://github.com/Zeex/samp-plugin-crashdetect/tree/master/include) subdirectory. Another example is kurta999's YSF, the include is actually buried deep in [`./sampsvr_files/pawno/include`](https://github.com/kurta999/YSF/tree/YSF_/sampsvr_files/pawno/include)!

This is easily solved, simply add the path relative to the repository root to the dependency string:

```json
{
    "entry": "gamemodes/my_gamemode.pwn",
    "output": "gamemodes/my_gamemode.amx",
    "dependencies": [
        "Zeex/samp-plugin-crashdetect/include"
    ]
}
```

This also works fine with versioned dependencies:

```json
{
    "entry": "gamemodes/my_gamemode.pwn",
    "output": "gamemodes/my_gamemode.amx",
    "dependencies": [
        "Zeex/samp-plugin-crashdetect/include:^4.18.1"
    ]
}
```

#### Can't find the .inc?

On GitHub, while browsing a repository you can [hit the `t` key to open the file finder](https://help.github.com/articles/using-keyboard-shortcuts/#source-code-browsing) and [type in `.inc`](https://imgur.com/a/vvWz8) to search for include files.

If the include file is not present in the repository, unfortunately there is nothing sampctl can do! You must pester the repository maintainer to include the Pawn library in the repository (this is good practice anyway). Link them to this section by clicking the 🔗 above and copying the URL!

---

## Maintenance and Updates

---

### How do I update sampctl?

#### Windows

Simply run `scoop update` followed by `scoop update sampctl`, more info: https://github.com/lukesampson/scoop/wiki/Quick-Start#updating-scoop

#### OSX

Simply run `brew update` followed by `brew upgrade sampctl`, more info: https://docs.brew.sh/FAQ.html

#### Linux

Simply run the [installation process](Linux) again.