# (Potential) Participants

- Adam Peterson (confirmed)
- Ann Almgren
- David Radice (confirmed, part time)
- Don Wilcox (confirmed)
- [Erik Schnetter](http://perimeterinstitute.ca/personal/eschnetter/) (confirmed). Interested in: High efficiency and scalability, novel discretization methods for the Einstein equations (e.g. based on staggered grids)
- Philipp Mösta (confirmed)
- [Roland Haas](https://www.ncsa.illinois.edu/~rhaas) (confirmed). Interested in: Cactus interface, Baikal code bindings, user-friendly interface to CarpetX
- Sam Cupp (confirmed)
- Soham Mukherjee (confirmed)
- Steve Brandt (confirmed)
- Vassili Mewes (confirmed)

# Preparation before workshop

- Download and compile cactusamrex code from https://bitbucket.org/eschnett/cactusamrex/ if intending to contribute to it
  - Instructions can be gleaned from `azure-pipelines/Dockerfile` and `azure-pipelines.yml`.
  - We are using amrex 20.05 as dependency. It is likely that amrex 20.06 will be released during the workshop; we will not yet upgrade.
  - There is another Docker file `docker/Dockerfile` with an associated `docker/README.md`. Read this for simple instructions.
- Run at least one sample simulation using the `WaveToyCarpetX` thorn and its `planewave.par` parameter file
- [![Slack](https://cdn.brandfolder.io/5H442O3W/as/pl546j-7le8zk-5guop3/Slack_RGB.png?width=75&height=31)](https://amrex.slack.com/archives/CPQGEELV6) most likely

## specific TODOs before workshop

- Roland to re-visit BaikalX code
- David to upload slides for THC presentation
- Adam if possible to upload slides for GR code presentation (if any)
- Erik to point to an XXX thorn / parfile / setup

# Topics to discuss

* re-visit relativistic hydro code, including staggered grids
   * Maxwell code
   * GR-RMHD code
   * port THC to CarpetX, has few entry point to code from schedule
   * might be worked on by PhD student of Philipp's
* update / test parfiles and thorns 
* make sure to test them / prune them

# Projects

* write a hydro code with CarpetX

# Remote connection

We are using Zoom to allow remote participation. Please use https://psu.zoom.com/j/469601441 to connect.

# Schedule

June 1st - 3rd (Mon - Wed)

| start |  end  |    time zone    |
|-------|-------|-----------------|
| 17:00 | 21:00 | Central EU time |
| 11:00 | 15:00 | Eastern US time |
| 10:00 | 14:00 | Central US time |
|  8:00 | 12:00 | Pacific time    |

## Monday (all times Eastern US times)

- 10:00 - 10:30: CarpetX status
- 10:30 - 11:00: [THC](https://github.com/rhaas80/amrex-meetup-2020/blob/master/THC_Overview.pdf)
- 11:00 - 11:30: projects
  - Maxwell code
  - GR-RMHD code
- 11:30 - 12:30 GPU efforts
- 12:30 - 13:30 Lunch
- 13:30 - 14:00 AMReX GR code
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
