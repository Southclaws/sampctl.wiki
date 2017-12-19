Dependencies of Pawn Packages use a specific string structure. Below is an example of every possible format for the package `ScavengeSurvive/velocity`:

- `ScavengeSurvive/velocity`
- `https://github.com/ScavengeSurvive/velocity`
- `http://github.com/ScavengeSurvive/velocity`
- `github.com/ScavengeSurvive/velocity`

As you can see, you can use a variety of different formats, the preferred format is simply `ScavengeSurvive/velocity` - the GitHub URL is only added just in case other services (such as BitBucket or GitLab) are added in the future.

## Versioning

There have been times in the past where a specific library has breaking changes in certain releases. The best examples of this are the MySQL plugin and the Streamer plugin.

For this example, we'll use the Streamer plugin. Some time in 2017 a version of the Streamer introduced a bug ([documented here](https://github.com/samp-incognito/samp-streamer-plugin/issues/205)) that resulted in a few versions being unstable. A lot of users preferred to stay with version 2.8.2 until that bug was found and fixed.

The version control features of sampctl directly help with this sort of thing. sampctl prefers the use of Semantic Versioning, which you can read more about [here](https://semver.org).

Here are some examples of a *versioned dependency*:

- `samp-incognito/samp-streamer-plugin:2.8.2` use 2.8.2 and ONLY 2.8.2
- `samp-incognito/samp-streamer-plugin:2.9.x` use latest 2.9 version (2.9.2 at the time of writing)

You can read more about the versioning syntax here: https://github.com/Masterminds/semver#basic-comparisons

## Dependency Tree

A package can depend on another package that also depends on packages. When you run `sampctl pacakage ensure` it will automatically get *all* the packages required for all dependencies and *their* dependencies. It does this to simplify the process of getting dependencies and make your job as a library developer or gamemode developer easier.

For example, if your gamemode doesn't use YSI at all but you're using a library that does, you don't need to explicitly add `Misiur/YSI-Includes` to *your* Package Definition file, as long as the library you're using (the one that needs YSI) has an up-to-date Package Definition that defines `Misiur/YSI-Includes` as a dependency.

When you run `sampctl package ensure`, it downloads everything to a folder named `dependencies`, you can open up this folder to check out what has been downloaded. But don't modify anything in here. If you need to modify a library, submit a pull request to be reviewed by the maintainer.

If the maintainer is inactive and you need to make changes, simply fork the project on GitHub, make your changes and then change their username in the dependency string to your own username. Be careful of creating too many forks though, it's always good to keep *one* copy of a library for everyone to use instead of diverging lots of small changes to many different accounts - this makes keeping updated difficult as you will need to keep `merge`ing or `rebase`ing to the original.