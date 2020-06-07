## Installing

Installing `sampctl` on Windows is a simple task and there are a couple of ways
you can choose from depending on your preferences.

### Installing with Scoop

If you've not head of [Scoop.sh](https://scoop.sh/) before, it's like `apt-get`
or `brew` for Windows.

Installing scoop is very easy, first make sure you have allowed PowerShell to
execute local scripts:

```powershell
set-executionpolicy remotesigned -scope currentuser
```

Then simply install Scoop:

```powershell
iex (new-object net.webclient).downloadstring('https://get.scoop.sh')
```

If you run into issues, make sure you
[read the Scoop Quick-Start Documentation](https://github.com/lukesampson/scoop/wiki/Quick-Start).

And installing `sampctl` is another one-liner:

```powershell
scoop bucket add southclaws https://github.com/Southclaws/scoops.git; scoop install sampctl
```

You can then run `sampctl` from PowerShell, CMD, git-bash, etc. but you will
need to restart any other open terminals if you installed scoop for the first time so
it is loaded into the `PATH` environment variable properly.

### Installing with Windows Subsystem for Linux

If you use Windows Subsystem for Linux (WSL) you can simply follow the
[Linux (Debian/Ubuntu)](Linux) installation instructions. This has not been
tested by me but I'm told that it works flawlessly.

### Installing Manually

If for some reason you can't use Scoop, you can install sampctl by hand.

1.  Create a directory on your `C:\` drive root named `sampctl`
2.  A Download a Windows release of sampctl and place the .exe file into the
    `sampctl` directory you created
3.  [Add `C:\sampctl\` to your system PATH](Windows-PATH)
4.  Open a new shell (PowerShell, Cmd or Bash) and type `sampctl` - if you did
    the above correctly, you'll see the sampctl help text

## Updating

### Updating with Installer

Just run the installer again.

### Updating with Scoop

Simply update your scoop metadata then upgrade the sampctl app itself:

```powershell
scoop update
scoop update sampctl
```

More information in the
[Scoop documentation](https://github.com/lukesampson/scoop/wiki/Quick-Start#updating-scoop).

### Updating Manually

Simply download the next version you want and overwrite the binary in `C:\sampctl`.