Writing a Pawn Package is a simple job, there is a template for a package with all the files you need in [this repo](https://github.com/Southclaws/pawn-package-template).

This starting-point will be integrated into the sampctl tool in future via `sampctl package init`.

---

Whether you're writing a new library form scratch or turning an existing project into a package, it's a pretty simple and quick job. This document contains all the information you need to create and maintain a Pawn Package.

## First Steps

The first step is to create a `pawn.json` or `pawn.yaml` file - it doesn't matter which format you choose, just pick your preferred format. If you've never used either, JSON is probably easier to read.

Your library *probably* uses the default SA:MP includes in some way, so I've included them below.

If you chose `pawn.json` then write this as the contents:

```json
{
    "entry": "test.pwn",
    "output": "test.amx",
    "dependencies": [
        "Southclaws/samp-stdlib"
    ]
}
```

And if you chose `pawn.yaml`, then use this:

```yaml
entry: test.pwn
output: test.amx
dependencies:
- Southclaws/samp-stdlib
```

## Find your Dependencies

You should know what your project depends on, if it's been a while then just refresh your memory by looking for all the `#include <...>` lines in your .inc script(s).

Then find the GitHub pages for all of those libraries and add their URLs to your `dependencies` field. So if your script looks like this:

```pawn
#include <YSI\y_hooks>
#include <YSI\y_iterate>
#include <md-sort>
```

Then your dependencies should look like this:

```json
{
    "entry": "test.pwn",
    "output": "test.amx",
    "dependencies": [
        "Southclaws/samp-stdlib",
        "Misiur/YSI-Includes",
        "oscar-broman/md-sort"
    ]
}
```

Or, in YAML:

```yaml
---
entry: test.pwn
output: test.amx
dependencies:
- Southclaws/samp-stdlib
- Misiur/YSI-Includes
- oscar-broman/md-sort
```

### Wait! I depend on a project that's *not on GitHub!* What Do I Do?

If your code requires code that has not been released on GitHub - no need to worry!

Either:

- Drop the maintainer a Private Message on SA:MP forums and ask them nicely to release it on GitHub.
- Drop me (@Southclaws - http://forum.sa-mp.com/member.php?u=50199) a PM and I'll sort it out ASAP!

If the maintainer is inactive or has left the SA:MP community, it's likely they don't mind their work being forked onto GitHub - but it's always polite to check first!

## Set up `test.pwn`

In the beginning of this, we set the `entry` and `output` field to use a file named `test.pwn`/`test.amx`. This is your *execution entry point* because we don't want to attempt to compile the library directly because, well, it's a library and doesn't/shouldn't contain a `main()` function.

A `test.pwn` (or whatever you choose to name it) is simply there to simulate a user including and using your library. This is a must for testing libraries before release and sampctl makes that process extremely simple!

You either want to:

- Create **unit tests** inside this script to make sure all your functions do what they should do. y_testing is a good library for this.
- Create basic tests (also known as "smoke tests") - this is where you simply set up a bunch of calls to your library functions, some `print`s and stuff, just to make sure everything is doing what it should. It's nice and quick to do these and if your library is not complex, this should be enough.
- Create in-game tests - if your library provides in-game functionality that players interact with, treat your `test.pwn` file as a fully fledged gamemode and fill it with classes, commands, vehicles, whatever you need to demonstrate or test your library.

### How do I Run Tests?

In the old days, if you wanted to write a library, you'd need to:

- download or get a server installation
- set the gamemode0 field in server.cfg
- make a gamemode (or use an existing gamemode)
- compile it (if you're using an existing gamemode, it could take a while and break your tests)
- install all your plugins

Not any more!

Just run `sampctl package run --forceBuild`!

This does all the hard work for you and automatically sets up a server with your `test.pwn` (or whatever you named it) as the running gamemode. You can quickly connect to `localhost:7777` and test your library without any of the hassle of setting up a full server.

This also allows you to set up quick demonstrations. No more bandicam free version YouTube videos! Just write in your library release forum topic:

> To test out the code, just download the package and run `sampctl package run --forceEnsure --forceBuild`

`--forceEnsure` will automatically run `sampctl package ensure` so all the dependencies are ready for building and `--forceBuild` will build the script before running it.

That's it.

That's literally it.

No more "how to install: download the inc, copy the inc into your pawno/includes, do a bunch of stuff, make sure you have YSI installed, make sure you have this other library installed, make sure you're using this plugin in your server.cfg, oh if you're on linux don't forget the .so on the plugins line" pure simplicity.

## Maintaining Your Package

### Versioning

The `dependencies` field allows versions to be specified. For more information on this, please read the [Dependencies](Dependencies) page.

sampctl uses [Git Tags - or GitHub Releases](https://help.github.com/categories/releases/) to specify versions of libraries. In order to tag your library at a specific version (similar to how Incognito does with the [Streamer Plugin](https://github.com/samp-incognito/samp-streamer-plugin/releases))

In order to create a tag, use the git command line:

```bash
git tag 1.0.0
```

Or use the GitHub releases feature to create a release (which also creates a tag).

Be sure to use [semantic versioning!](https://semver.org)

### Updating Dependencies

Remember, if you modify your script to either require a new library or you've removed an #include line then update your `pawn.json`/`pawn.yaml` file too - otherwise users of your library will either be downloading unnecessary packages or getting build errors where they are missing include files.