This page contains development and support statuses for various components.

All information is for the stable version **58.0.3029.110-1**, unless otherwise indicated.

Table of Contents:

* [Platform support](#platform-support)
* [Utilikit configuration types](#utilikit-configuration-types)
* [Packaging types](#packaging-types)

## Platform support

Notes about platform support statuses:

TODO

## Utilikit configuration types

(These are files in `resources/configs`)

Some notes about the status of `utilikit` configuration types (which are directly used, not inherited):

* `archlinux` - **Broken**. Platform needs development.
* `debian_stretch` - Working
* `linux_conservative` - **Unknown**. Needs testing and development.
* `linux_official` - **Unknown**. Needs testing and development.
* `macos` - Working
* `windows` - **Broken**. Platform needs development.

## Packaging types

(These are files in `resources/packaging`)

Some notes about the status of packaging types:

* `debian` - See subtypes
    * `conservative` - Working, but maybe not all platforms.
    * `standard` - Working
* `linux_official` - Depends on the `linux_official` utilikit configuration type.
* `linux_simple` - Working
    * Needs a few tweaks. See TODO in build script in `develop` branch.
* `macos` - Working
