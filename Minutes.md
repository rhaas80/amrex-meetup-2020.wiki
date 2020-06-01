# Minutes

## CarpetX
* Erik gave overview of CarpetX design, what driver is, choices done
* use our own Silo format due to BoxLib3d output creating too many files
* Elias is using Chombo-like HDF5 for which there was a [pull request](https://github.com/AMReX-Codes/amrex-backup/commit/d158ef48d4c5011e6a4b71fdd3cfbaa8ab6dcee6) at one point

### porting issues
David asked about changes required to port a code to CarpetX
* needs READS / WRITES
* scheduled functions are multi-threaded and tiled, so code must be thread safe
  * get extra "thread-ghosts" information
  * must not write twice to same tile (with ghosts) assuming first write is visible in second write
* memory layout of vertex / cell centered is different
* currently default to cell centered grids, will likely change (Roland)
* currently most things re-implemented, but will add more backwards compatibility
* currently has its own boundary implementation
  * periodic (via AMReX)
  * reflection
  * "evolution type" in RHS
  * request to add support for 90degree, 180degree, slab-like for spherical coordinates
* thorns of interest
  * AHFinderDirect: could be ported, have our own
  * QuasiLocalMeasures: no port yet, uses grid arrays which are not yet supported
* goals of workshop: 
  * find out what is missing
  * find out where we did things differently

### currently implemented
* non-rel hydro
* wave equation
* Z4c
* horizon finder, but does not quite work yet
* Weyl, done somewhat differently than in WeylScal4, needs 2nd time derivatives to compute Riemann tensor

## THC
David presented the design ideas behind THC.
* aims to separate physics and infrastructure
* based on design ideas of CLAWPACK
* had some discussion about what may need to be changed to hook into CarpetX
* has some support for DG methods
  * flat space only
  * no shocks
  * everything stored as Cactus grid function, grouping of data points into DG cells using "chunking" in Carpet
  * uses Llama like mulitpatch for DG cells
  * amr operators already present, only fluxes are communicated
* subcycling in time:
  * handled via Driver
  * store fluxes for Refluxing thorn to update the cells
  * with DG could synchronize only fluxed, for FV one needs to variables in the ghost zones (if going beyond 1st order)
* Vassili asked about what to best reconstruct
  * conservatives are not done by a code David knows about
  * best would be do use characteristic variables, however doing is expensive
  * done in some versions of THC but not in FV code at this point
