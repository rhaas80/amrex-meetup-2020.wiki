# Minutes

## CarpetX
* Erik gave overview of CarpetX design, what driver is, choices done
* use our own Silo format due to BoxLib3d output creating too many files
* Elias is using Chombo-like HDF5 for which there was a pull request at one point

### currently implemented
* non-rel hydro
* wave equation
* Z4c
* horizon finder, but does not quite work yet
* Weyl, done somewhat differently than in WeylScal4, needs 2nd time derivatives to compute Riemann tensor