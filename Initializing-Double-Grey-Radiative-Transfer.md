Starting from the Held-Suarez benchmark test case which uses a Newtonian cooling scheme, these are the changes you need to make to enable the double-grey radiative transfer module. The file to be modified is `earth_sync.thr`.

1. First, remove the Held-Suarez benchmark setup by changing `core_benchmark = NoBenchmark`.
2. Then, set `radiative_transfer = true`.
3. And so forth.