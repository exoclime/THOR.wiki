#FAQ
## The simulation crashed, how do I find where it failed?
- Look at the file numbers to find at what point it fails.
- With some initial conditions, the integration can diverge or oscillate and amplify. Check the content of files, see if you have NaNs.
- You can use the debug helper tools to check for CUDA errors, check the content of arrays for NaNs, or compare to a previous run of the simulation to see in what steps of the integration loop values became different.
