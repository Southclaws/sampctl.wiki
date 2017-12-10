You can use sampctl to easily add continuous integration to Pawn packages.

Because sampctl handles the downloading of the compiler and all dependencies, if your project is set up as a Pawn package already then it's very simply to get it running on a CI service such as TravisCI.

## TravisCI

Add the following `.travis.yml` to your repository:

```yaml
language: cpp
sudo: enabled
install:
- curl https://raw.githubusercontent.com/Southclaws/sampctl/master/install-deb.sh | sh
jobs:
  include:
    - stage: ensure
      script: sampctl package ensure
    - stage: build
      script: sampctl package build
    - stage: test
      script: sampctl package run
```

This config includes three job stages: the ensure stage which downloads dependencies, the build stage which compiles the script and the run stage which you would use to run tests.
