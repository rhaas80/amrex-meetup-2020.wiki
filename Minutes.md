# Minutes

## Plans for day 2
* Vassili looked into into spherical coordinates and derefinement in AMReX
  * will need help with AMReX infrastructure
  * AMReX structured block MR, not eg octree based
  * Erik, Vassili, Weiqun chatted about this in the "general" AMReX chat
* Erik looked into slab-like code for boundary conditions
  * might work today on sub-cycling in time if there is interest
  * Roland would be interested
* Adam cleaned up code generator, finished larger run on Cori
  * will continue to work on code generator
  * will put link to to repo into chat
* Don compiled and ran AMReX-GR code for cori GPU test cluster
  * compiled out of the box
  * seems to produce almost identical answers (roundoff after 5 steps)
  * will do more detailed profiling and scaling tests today, very rough speedup number is 5x faster
* Soham will look at restriction and prolongation operators from paper from yesterday (Balsara type?)
  * looking at higher order prolongation ops and divergence and curl preserving ops in paper
  * Erik and Soham discussed some of the properties of the operators
* Elias is working on restriction / prolongation operations
  * had some discussion about benefit of having cell centered "sample" values compared to cell centered "volume average" values
  * would avoid some interpolation from corners (vertices) to cell-interface-centeres
  * might want a generic like interpolation routine that is consistent among all types of centerings and types of variables
* Philipp familiarized himself with parallel_for construct, started compiling things on laptop and summit
  * working on getting AMReX to compile
  * how much fine control is required in loop constructs to use GPUs efficiently
  * 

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

## projects
* not directly implement the full thing in workshop
  * think about what is needed, at infrastructure level
  * toy code to test this
  * what to do, what not to do eg for staggered variables
* Elias looked at bit at staggered grid functions in the code, there does not seem to be something modern
  * would be good for MHD code
  * Erik has AMR some staggered ops for this in CarpetX (not yet AMReX)
  * no divergence preserving operators, eg Kiuchi's (?) work
    * required eg when creating new fine grids. Simple for linear order interpolation orders, for higher orders one needs Whitney (?) forms
    * some AMReX codes use E and B fields (eg CASTRO and WarpX) where B field has its own grid. Likely just second order. TODO:to follow up on this.
  * Vassili used A-field formulation successfully
    * staggered A-field (on a single mesh) is equivalent to staggered B-field scheme, hard to do in spherical grid though
    * filtering (to reduce CFL condition effect) is more difficult in A-field in the theta direction
    * can more easily extend centered scheme to higher order
  * Elias looked at differences between cell-centered A-field (and dissipation) and edge-centered A-field as in IllinoisGRMHD and found that this affects energy conservation. Does not handle refluxing of magnetic flux at mesh refinement correctly without extra effort though.
  * David (without advocating the scheme) says that for cell centered A-field schemes one can slope limit 2nd derivatives that may get around need for dissipation, [paper](https://arxiv.org/pdf/1007.2606.pdf)
  * would need to check what support is present in ARMeX infrastructure, in particular what order is required (beyond 2nd order is hard)
    * implementing schemes using a good test code that checks the properties of the operator
    * existing operators by Balsara (?) are complex already
    * 2nd order operators would already be a good start, given the presence of shocks, noise on the grid and usually better stability for lower order schemes. For studying turbulence things would be different.
  * divergence cleaning
    * Elias has a divergence cleaning code working that keeps the cleaning field as part of the fluxes (splits characteristic speeds, trivial for SR harder for GR) and works for BNS merger simulation
    * projection to tetrad (SR) does not seem to help for cleaning
  * projecting out divergence seems to work for incompressible fluid
    * requires elliptic solver for projection
    * Elias mentioned group that claims there method is as good as a hyperbolic system
    * depends one timestep, different between compressible and incompressible fluid
    * Erik reports estimate 10s of % for elliptic solve, if not done every step (and assuming ~6 evaluations for solve)

## GPU efforts
Philipp presented GPU efforts

* started with OpenMP offload
* better strategies? Kokkos?
* how does one interact with AMReX? Philipp with contact ExaStar collaboration.
* no know how well done GPU support is in AMReX is right now
* beyond just getting faster results, since ExaScale systems will use GPUs, not having GPU support will mean not getting any time

In CASTRO:
* easy if now temporaries needed
* if temps (eg derivatives needed) create temporary FABs in mfiter loop
* have special code to keep temporaries in scope for GPU
* if temporaries are used only for a single thread, one still needs to worry due to using unified memory and having a single unified memory arena

## AMReX GR
Adam presented the code generator framework that he developed and showed results for the qc0 binary inspiral.

* somewhat inspired / using NRPy+ but separate code
* developed solver for initial data, using same code generator to generate expressions, currently using a relaxation method
* code is currently developed for CPU but should work on GPU
* lower level interface (CUDA launch etc) are not normally exposed
* parallel_for is the place where CUDA kernel launch happens, so is a couple of ms