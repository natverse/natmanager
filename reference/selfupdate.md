# Update the \`natmanager\` package itself.

Update the \`natmanager\` package itself.

## Usage

``` r
selfupdate(
  source = c("GITHUB", "CRAN"),
  upgrade.dependencies = TRUE,
  force = FALSE,
  method = c("pak", "remotes"),
  ...
)
```

## Arguments

- source:

  Location from which to obtain a newer version of natmanager. Defaults
  to GITHUB since this may well have a newer version than the CRAN
  package repository.

- upgrade.dependencies:

  Whether to upgrade dependencies of requested packages See the
  `upgrade` argument of
  `pak::`[`pkg_install`](https://pak.r-lib.org/reference/pkg_install.html)
  or
  [`install_github`](https://remotes.r-lib.org/reference/install_github.html)
  for details. The default value (`FALSE`) will do the minimum amount to
  enable you to install the package(s) you have requested. In contrast
  `TRUE` will go ahead and upgrade all dependencies to the latest
  version; `pak` will potentially install source packages to do this.

- force:

  Force self update even if there doesn't seem to be an update (default
  `FALSE`)

- method:

  Whether to use the [`pak`](https://pak.r-lib.org/reference/pak.html)
  (now the default) or
  [`install_github`](https://remotes.r-lib.org/reference/install_github.html)
  package for installation.

- ...:

  extra arguments to pass to
  `pak::`[`pkg_install`](https://pak.r-lib.org/reference/pkg_install.html)
  or
  `remotes::`[`install_github`](https://remotes.r-lib.org/reference/install_github.html).

## Value

Logical indicating whether an update was required (invisibly).

## See also

[`install`](https://natverse.org/natmanager/reference/install.md)

## Examples

``` r
if (FALSE) { # \dontrun{
natmanager::selfupdate()
} # }
```
