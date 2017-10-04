`sampctl` has a set of subcommands that are detailed by running `sampctl --help`.

# Commands

## `sampctl init` or `sampctl i`
initialise a sa-mp server folder with a few questions, uses the cwd if --dir is not set

## `sampctl run` or `sampctl r`
run a sa-mp server, uses the cwd if --dir is not set

## `sampctl download` or `sampctl d`
download a version of the server, uses latest if --version is not specified

## `sampctl exec` or `sampctl e`
execute an amx file as a SA:MP gamemode for quick testing in a temporary server installation

# Flags

## `--version`
server version - corresponds to http://files.sa-mp.com packages without the .tar.gz (default: "0.3.7")

## `--dir`
working directory for the server - by default, uses the current directory (default: ".")

## `--container`
starts the server as a Linux container instead of running it in the current directory

## `--endpoint`
endpoint to download packages from (default: "http://files.sa-mp.com")

## `--app-version` or `-V`
show the app version number
