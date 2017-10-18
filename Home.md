# What is this?

This Wiki contains some information that quickly changes, such as some development notes.

For documentation, see the files in the repository.

# Statuses

This section contains information for the current stable, unless otherwise indicated.

## Status of utilikit configuration types

(These are files in `resources/configs`)

Some notes about the status of `utilikit` configuration types (which are directly used, not inherited):

* `archlinux` - **Broken**. Platform needs development.
* `debian_stretch` - Working
* `linux_conservative` - **Unknown**. Needs testing and development.
* `linux_official` - **Unknown**. Needs testing and development.
* `macos` - Working
* `windows` - **Broken**. Platform needs development.

## Status of packaging types

(These are files in `resources/packaging`)

Some notes about the status of packaging types:

* `debian` - See subtypes
    * `conservative` - Working, but maybe not all platforms.
    * `standard` - Working
* `linux_official` - Depends on the `linux_official` utilikit configuration type.
* `linux_simple` - Working
    * Needs a few tweaks. See TODO in build script in `develop` branch.
* `macos` - Working