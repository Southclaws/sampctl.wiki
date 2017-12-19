Writing a Pawn Package is a simple job, this document contains two main sections:

- [Writing a Package From Scratch](#from-scratch)
- [Turning an Existing Project into a Package](#existing-project)

# From Scratch

If you are starting a new library, simply clone [this repo](https://github.com/Southclaws/pawn-package-template) as a starting point:

```
mkdir my-new-pawn-package
cd my-new-pawn-package
git clone https://github.com/Southclaws/pawn-package-template .
rm -rf .git
git init
```

This process will integrated into the sampctl tool in future via `sampctl package init`.

# Existing Project

An existing project should be pretty simple to turn into a Pawn Package.

The first step is to create a `pawn.json` or `pawn.yaml` file - it doesn't matter which format you choose, just pick your preferred format. If you've never used either, JSON is probably easier to read.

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
```