# Participants

- [Adam Peterson](https://ccse.lbl.gov/people/apeterson/index.html). Interested in GR(MHD) code generation, and ETK/AMReX interfacing. [Example of lapse](https://github.com/rhaas80/amrex-meetup-2020/raw/master/alphaSpiral3.mp4).
- [David Radice](http://personal.psu.edu/~dur566/). Interested in: Porting WhiskyTHC to CarpetX & implementing new physics into the code (resistive MHD, radiation transport).
- Don Wilcox
- [Erik Schnetter](http://perimeterinstitute.ca/personal/eschnetter/). Interested in: High efficiency and scalability, novel discretization methods for the Einstein equations (e.g. based on staggered grids)
- Philipp Mösta Interested in: CarpetX & GPUs. Will work on CarpetX and GPUs.
- [Roland Haas](https://www.ncsa.illinois.edu/~rhaas). Interested in: Cactus interface, Baikal code bindings, user-friendly interface to CarpetX
  - will work on making it possible to write single code base to work with CarpetX and regular Cactus, possibly port WeylScal4 code
  - will spy on GPU work
- [Sam Cupp](https://www.linkedin.com/in/scupp/). Interested in: ETK and Cactus interface, whatever Steve tells me to do.
- Soham Mukherjee. Interested in: CarpetX (developing/testing higher-order restriction/prolongation operators.)
- [Steve Brandt](http://cct.lsu.edu/~sbrandt/). Interested in AMReX, NRPy+, GPUs, and the Gateway/Portal.
- [Vassili Mewes](https://www.olcf.ornl.gov/directory/staff-member/vassilios-mewes/). Interested in: CarpetX and GPUs for spherical coordinates. 

# Preparation before workshop

- Download and compile cactusamrex code from https://bitbucket.org/eschnett/cactusamrex/ if intending to contribute to it
  - Instructions can be gleaned from `azure-pipelines/Dockerfile` and `azure-pipelines.yml`.
  - We are using amrex 20.05 as dependency. It is likely that amrex 20.06 will be released during the workshop; we will not yet upgrade.
  - There is another Docker file `docker/Dockerfile` with an associated `docker/README.md`. Read this for simple instructions.
- Run at least one sample simulation using the `WaveToyCarpetX` thorn and its `planewave.par` parameter file
- [![Slack](https://cdn.brandfolder.io/5H442O3W/as/pl546j-7le8zk-5guop3/Slack_RGB.png?width=75&height=31)](https://amrex.slack.com/archives/CPQGEELV6)

# Topics to discuss

* re-visit relativistic hydro code, including staggered grids
   * Maxwell code
   * GRMHD code
   * port THC to CarpetX, has few entry point to code from schedule
   * might be worked on by PhD student of Philipp's
   * BaikalX and code generation. [Lapse for QC0](https://github.com/rhaas80/amrex-meetup-2020/raw/master/baikalx_c4e9dfe_qc0_lapse.mp4)
* update / test parfiles and thorns 
* make sure to test them / prune them

# Projects

* write a hydro code with CarpetX

# Remote connection

We are using Zoom to allow remote participation. Please use https://psu.zoom.us/j/469601441?pwd=K1A3VDZldE8za3AxMmw4RlhDaWZVQT09 to connect.

# Schedule

June 1st - 3rd (Mon - Wed)

| start |  end  |    time zone    |
|-------|-------|-----------------|
| 17:00 | 21:00 | Central EU time |
| 11:00 | 15:00 | Eastern US time |
| 10:00 | 14:00 | Central US time |
|  8:00 | 12:00 | Pacific time    |

## Monday (all times Central US times)

- 10:00 - 10:30: [CarpetX](https://github.com/rhaas80/amrex-meetup-2020/raw/master/CarpetX.pdf)
- 10:30 - 11:00: [THC](https://github.com/rhaas80/amrex-meetup-2020/raw/master/THC_Overview.pdf)
- 11:00 - 11:45: projects
  - Maxwell code
  - GRMHD code
- 11:45 - 12:30 Lunch
- 12:30 - 13:30 GPU efforts
- 13:30 - 14:00 [AMReX GR code](https://github.com/rhaas80/amrex-meetup-2020/raw/master/CodeGen.pptx)
- 14:00 - 15:00 work

## Tuesday

- 10:00 - 10:30: status update
- 10:30 - 15:00: work

## Wednesday

- 10:00 - 10:30: status update
- 10:30 - 14:00: work
- 14:00 - 15:00: summary of results, future plans

# Ideas

## Discussion Summary
