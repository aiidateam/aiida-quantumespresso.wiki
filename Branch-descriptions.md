## master
This branch will always be in a working state as it will point to the latest official release

## develop
Features and bug fixes are merged into this branch as long as the changes are compatible with the latest release of `aiida_core`

## future-release
Any changes that depend on a version of `aiida_core` that has not yet been released will break the tests and therefore won't be able to be merged into `develop`. To maintain continuous integration for these changes one should use the `future-release` branch in which it is allowed to force the installation of a specific commit of `aiida_core` in the Travis build. As soon as the required version of `aiida_core` is released, this branch should be merged into develop and a release of `aiida_quantumespresso` should be made in parallel.