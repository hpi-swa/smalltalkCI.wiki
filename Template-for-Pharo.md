```yml
language: smalltalk
sudo: false
smalltalk:
  - Pharo-alpha
  - Pharo-stable
  - Pharo-5.0
  - Pharo-4.0
  - Pharo-3.0
  # - Pharo-2.0                   # requires `sudo: true` and `BUILDERCI=true`
  # - Pharo-1.4                   # requires `sudo: true` and `BUILDERCI=true`
  # - PharoCore-1.2               # requires `sudo: true` and `BUILDERCI=true`
  # - PharoCore-1.1               # requires `sudo: true` and `BUILDERCI=true`
env:
  global:
    - BASELINE="myProject"
    # - TESTS="PackagesToTest"    # RegEx, i.e.: [A-Z].*, default is defined as BASELINE.*
    # - BASELINE_GROUP="default"  # Name of the group to load from baseline
    # - PACKAGES="."              # Directory where Filetree looks for package
    # - BUILDERCI=false           # Set to `true` for builderCI fallback
```