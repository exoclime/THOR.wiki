#FAQ
## The simulation crashed, how do I find where it failed?
- Look at the file numbers to find at what point it fails.
- With some initial conditions, the integration can diverge or oscillate and amplify. Check the content of files, see if you have NaNs.
- You can use the debug helper tools to check for CUDA errors, check the content of arrays for NaNs, or compare to a previous run of the simulation to see in what steps of the integration loop values became different.

### Some guidance:
- When the model crashes, this usually involves solving for the pressure in Equations 35 and 36 in Mendonca et al. 2016. This is done in `Density_Pressure_Eqs` in `src/headers/dyn/thor_fastmodes.h`. 
- The instability occurs when a negative value is returned for <a href="https://www.codecogs.com/eqnedit.php?latex=(\rho&space;\theta)^{[\tau&space;&plus;&space;\Delta&space;\tau]}" target="_blank"><img src="https://latex.codecogs.com/svg.latex?(\rho&space;\theta)^{[\tau&space;&plus;&space;\Delta&space;\tau]}" title="(\rho \theta)^{[\tau + \Delta \tau]}" /></a> ("entropy density", essentially) in Equation 35--solving for the pressure in Equation 36 will then result in a NaN.

- While there are a number of physical and numerical causes of the instability, the most common problem seems to be vertical waves reflecting off the top boundary of the model.