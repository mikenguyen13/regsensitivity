# Submission notes

## Update

This update corrects wrong results. With a finite `rybar` and `cbar = 0`,
version 0.3.1 returned an identified set reflected around the
medium-regression coefficient, so the bounds and the breakdown points
computed from them were off. A user reported the error and sent the fix.
A new test compares the bounds with the restrictions that define them.

The update also makes the Oster results independent of the units of the
data, adds a `fe` argument that absorbs fixed effects, and adds
`regsen_control()`, which sets the budget of the global optimizer.

## Reverse dependencies

There are none.

## Test environments

* local Windows 11, R 4.4.3
* GitHub Actions: macOS-latest (R-release), macOS 15 Intel (R-release),
  windows-latest (R-release), and ubuntu-latest under R-devel, R-release
  and R-oldrel-1
* Intel MKL and ATLAS BLAS (R-hub containers on GitHub Actions)

## R CMD check results

`R CMD check --as-cran` on the built tarball, local Windows 11:

0 errors | 0 warnings | 2 notes

* "checking CRAN incoming feasibility": the ORCID iD and its URL are listed
  as possibly invalid because orcid.org answers automated requests with
  status 403. The iD resolves through the ORCID public API.
* "checking for future file timestamps: unable to verify current time".
  The time service could not be reached from the local machine.

## Check time

The test suite marks its slowest cases, the bootstrap tests and the
Oster cases that need a global optimization over a nonconvex constraint
set, with `skip_on_cran()`. The full suite runs on every push under
GitHub Actions.
