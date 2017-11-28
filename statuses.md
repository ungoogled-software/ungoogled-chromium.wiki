This page contains development and support statuses for various components.

**PLEASE NOTE**: All information in this document is for version **62.0.3202.94-1**, unless otherwise indicated.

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
* `debian_stretch` - **Working**
* `linux_conservative` - **Unknown**. Needs testing and development.
* `linux_official` - **Unknown**. Needs testing and development.
* `macos` - **Broken**. See [#291](//github.com/Eloston/ungoogled-chromium/issues/291)
* `opensuse` - **Unknown**. Needs testing and development.
* `windows` - **Broken**. Support needs to be re-added. See [#215](//github.com/Eloston/ungoogled-chromium/issues/215)

## Packaging types

(These are files in `resources/packaging`)

Some notes about the status of packaging types:

* `debian` - See subtypes
    * `conservative` - **Broken**. Being rewritten as a patch for #248.
    * `standard` - Working
* `linux_official` - Depends on the `linux_official` utilikit configuration type.
* `linux_simple` - Working
    * Needs a few tweaks. See TODO in build script in `develop` branch.
* `macos` - Working
