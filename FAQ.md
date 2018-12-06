# FAQ
# The simulation crashed, how do I find where it failed?
- Look at the file numbers to find at what point it fails.
- With some initial conditions, the integration can diverge or oscillate and amplify. Check the content of files, see if you have NaNs.
- You can use the debug helper tools to check for CUDA errors, check the content of arrays for NaNs, or compare to a previous run of the simulation to see in what steps of the integration loop values became different.

### Some guidance:
- When the model crashes, this usually involves solving for the pressure in Equations 35 and 36 in Mendonca et al. 2016. This is done in `Density_Pressure_Eqs` in `src/headers/dyn/thor_fastmodes.h`. 
- The instability occurs when a negative value is returned for <a href="https://www.codecogs.com/eqnedit.php?latex=(\rho&space;\theta)^{[\tau&space;&plus;&space;\Delta&space;\tau]}" target="_blank"><img src="https://latex.codecogs.com/svg.latex?(\rho&space;\theta)^{[\tau&space;&plus;&space;\Delta&space;\tau]}" title="(\rho \theta)^{[\tau + \Delta \tau]}" /></a> ("entropy density", essentially) in Equation 35--solving for the pressure in Equation 36 will then result in a NaN.

- While there are a number of physical and numerical causes of the instability, the most common problem seems to be vertical waves reflecting off the top boundary of the model.

# I changed some code and now I get compile errors! How do I know what went wrong?
- The *absolute first* thing to try is to `make clean`, then attempt to recompile. The Makefile only recompiles code components that have been altered. Nine times out of ten, this works fine. Sometimes, however, the code you changed will clash in some way with compiled (and unchanged) code. The `make clean` command removes all the pre-compiled code so that you can start fresh.
- When you compile with the `-j8` flag, the compilation is parallelized. This makes it hard to tell which step or section of code is killing the make process. Try removing the flag so that compilation is done serially. 

# What do I do if there compatibility issues with CUDA and gcc/g++?
- Note: we are currently attempting to develop a knowledge base of CUDA and gcc compatibility. Please inform us or open issue when you encounter them, as there are numerous versions of CUDA toolkit and gcc/g++.
- The CUDA compiler `nvcc` invokes `gcc` or `g++`, but different versions of this compiler have limited compatibility with gcc/g++. Here are limitations we have encountered:
- CUDA 9.x requires gcc/g++ version < 7
- CUDA 8.x requires gcc/g++ verions < 6


# I found a bug! What do I do?
Check that it's a bug, and not the simulation getting unstable and in an unphysical state. 
If it's a bug in the engine, try to find a way to reproduce it and report it in the issue tracker on github. 
For some info on how to report, have a look at our [bug reporting](Bug-reporting) page.