## What is a "Package"?

**Pawn Packages** are similar in concept to the tools in other languages that allow users to distribute code as self-contained "boxes" of code, documentation, tests and other metadata:

- NPM Packages
- Ruby Gems
- Python Packages
- Perl Modules

All these tools make it extremely simple and quick to get code that someone else has written and use it in your own code. This is one thing that has been missing from the Pawn community until now.

## What Does a Pawn Package Require?

At the most basic level, a GitHub repository with a .inc file in it is a Pawn Package. You could add that repository URL to your own Package Definition's `dependencies` list and it would probably work perfectly.

However, if that repository contained code that required, for example, YSI to run properly - it would not work perfectly unless you manually included YSI in your own `dependencies` (even if *your* code did not depend on YSI).

To avoid situations like this, all Pawn repositories on GitHub should include a [Package Definition File](Package-Definition-Reference) (either `pawn.json` or `pawn.yaml` depending on your preference) which would declare a list of dependencies.

Once we, as a community, reach that point - writing a library that required other code would be trivial!

## Examples

Since I (@Southclaws) developed sampctl, I have naturally attempted to spearhead the sampctl revolution by first turning all my own Pawn libraries on GitHub into Pawn Packages.

The following list is a collection of "good examples" of Pawn Packages for reference:

- [Scavenge and Survive](/Southclaws/ScavengeSurvive) - this is a gamemode package, it also contains a `samp.json` file. It's also undergoing a massive re-structuring so don't attempt to build it yet!
- [Scavenge and Survive Packages](/ScavengeSurvive) - this GitHub account contains all the packages that support the Scavenge and Survive gamemode. Every single one of these repositories is an actively maintained and up-to-date package. A lot of these packages depend on each other, providing a great example of a dependency tree.
- [RIDE-2DAY/TrafficLights](/RIDE-2DAY/TrafficLights)
- [RIDE-2DAY/vSync](/RIDE-2DAY/vSync)
