```yml
language: smalltalk
sudo: false
smalltalk:
  - Squeak-trunk
  - Squeak-5.0
  - Squeak-4.6
  - Squeak-4.5
  # - Squeak-4.4                        # requires `sudo: true` and `BUILDERCI=true`
  # - Squeak-4.3                        # requires `sudo: true` and `BUILDERCI=true`
env:
  global:
    - BASELINE="myProject"
    # - BASELINE_GROUP="TravisCI"       # Name of the group to load from baseline
    # - PACKAGES="packages"             # Directory where Filetree looks for packages
    # - FORCE_UPDATE="false"            # Forces image update if set to `true` 
    # - RUN_SCRIPT="CustomRunScript.st" # .st file relative to your project's root
    # - EXCLUDE_CATEGORIES=""           # comma-separated list of category prefixes to exclude from testing
    # - EXCLUDE_CLASSES=""              # comma-separated list of class names to exclude from testing
    # - BUILDERCI=false                 # Set to `true` for builderCI fallback
```