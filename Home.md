Welcome to the GODAS20 wiki.

This wiki page will be populated during development and testing. For now, check and if possible update the FAQ.

# FAQ or Just Asked Questions (JAQ)
[FAQ](https://github.com/NOAA-EMC/godas/wiki/FAQ)

# Basic plotting utilities
Meant for debugging and quick diagnoses of the DA cycle.
* To start the interactive map \
`pathtothesocabundle/soca-bundle/soca/scripts/plot/oceanviem.py -i /path/to/your/experiments/Data/*_out.*.nc` \
The above will launch an interactive map showing the observation assimilated during the cycle.
  * Right click of the mouse will plot horizontal rmsd's for all observations
  * Left click pointed at an observation will plot a profile at the observation locations showing the observations, background and analysis.
 