## Regrid: transforming from the icosahedral grid to a latitude-longitude grid

The mjolnir library/folder contains tools to transform from the icosahedral grid (not convenient for plotting) to a latitude-longitude grid (easy for plotting). The `regrid` command can be invoked on the command line, similar to invoking `mjolnir`:
```
regrid -i <initial_file> -l <last_file> <simulation_folder>
```
So, for example
```
regrid -i 10 -l 20 earth_hs
```
will regrid the data in the folder `earth_hs` from file index `10` to `20`. 