To install `sampctl` on Debian/Ubuntu via the .deb file, run this:

```bash
curl https://raw.githubusercontent.com/Southclaws/sampctl/master/linux-install.sh | sh
```

Check out the file `linux-install.sh` in the root of the repository to see what it does.

In short:

- Queries the GitHub API for the latest release URL
- Runs `wget` on that URL and downloads the .deb file to `tmp.deb`
- Runs `sudo dpkg -i tmp.deb` to install the package
