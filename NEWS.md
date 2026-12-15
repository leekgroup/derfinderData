# derfinderData 2.32.2

SIGNIFICANT USER-VISIBLE CHANGES

* Added Nicholas J. Eagles (@Nick-Eagles) as a contributor (`ctb`). Nick
helps maintain `derfinderData`.

# derfinderData 2.32.1

* This release version now has the same code as the development version
2.33.1, with the changes listed below for version 2.33.1.

# derfinderData 2.33.1

MINOR IMPROVEMENTS

* Updated the GitHub Actions workflow with `biocthis::use_bioc_github_action()`
from `biocthis` version 1.25.24, keeping the lines specific to `derfinderData`.
* Added the R-universe GitHub Actions workflow with
`biocthis::use_bioc_runiverse_action()`. It runs the same build, check, and
`BiocCheck` steps that R-universe runs for Bioconductor packages. The `README`
now has two R-universe badges: one for the Bioconductor R-universe checks at
<https://bioc.r-universe.dev/derfinderData> and one for the results of this workflow.
* The `URL` field of `DESCRIPTION` and `_pkgdown.yml` now include the URL of
the documentation website, as `pkgdown::check_pkgdown()` requires.

# derfinderData 2.5.3

SIGNIFICANT USER-VISIBLE CHANGES

* Now using BiocStyle for the vignette.

# derfinderData 2.5.1

SIGNIFICANT USER-VISIBLE CHANGES

* Documentation website is now available at
http://leekgroup.github.io/derfinderData/. It gets updated with every commit on
the master branch (bioc-devel) using GitHub Actions and pkgdown.

# derfinderData 2.3.4

* Added a `NEWS.md` file to track changes to the package.

# derfinderData 0.103.1


BUG FIXES

* Fixed how age in PCW was transformed to age in years for the fetal samples

# derfinderData 0.99.0

NEW FEATURES

* Preparing to submit to Bioconductor.
* Added a vignette.
