## Regrid: transforming from the icosahedral grid to a latitude-longitude grid

### Basics
The mjolnir library/folder contains tools to transform from the icosahedral grid (not convenient for plotting) to a latitude-longitude grid (easy for plotting). The `regrid` command can be invoked on the command line, similar to invoking `mjolnir`:
```
regrid -i <initial_file> -l <last_file> <simulation_folder>
```
So, for example
```
regrid -i 10 -l 20 earth_hs
```
will regrid the data in the folder `earth_hs` from file index `10` to `20`. 

**The current regrid process requires PyCUDA and a GPU.**

### Vertical coordinate: pressure vs. height
For some types of plots, it makes sense use pressure as the vertical coordinate. This requires doing some interpolation from altitude/height to pressure. Currently, we do this by simple linear interpolation (old versions of the mjolnir/regrid code used PCHIP interpolation, which is almost certainly overkill). 