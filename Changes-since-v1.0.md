### Changes since version 1.0.0

* Addition of "tidally-locked Earth", "shallow hot jupiter", and "deep hot jupiter" __benchmark__ tests (see [Heng, Menou, & Phillips, 2011](https://academic.oup.com/mnras/article/413/4/2380/962712))

* Inclusion of __grey radiative transfer__ (see [Mendonca, J.M., Malik, M., Demory, B.-O., & Heng, K., AJ, 155, 150, 2018](http://iopscience.iop.org/article/10.3847/1538-3881/aaaebc/meta))

* Inclusion of top-of-atmosphere __Rayleigh drag__ ("sponge layer") (see [Mendonca, J.M., Tsai, S.-M., Malik, M., Grimm, S.L., & Heng, K.](http://adsabs.harvard.edu/abs/2018arXiv180800501M))

* Addition of __"conservation"__ routines, which calculate energy, entropy, mass, and angular momentum

* Inclusion of __dry convective adjustment__ scheme for sub-grid scale convection (used, though not detailed, in [Mendonca, J.M., Malik, M., Demory, B.-O., & Heng, K., AJ, 155, 150, 2018](http://iopscience.iop.org/article/10.3847/1538-3881/aaaebc/meta))

* Addition of __insolation__ calculation allowing for arbitrary orbit/rotation state (used with radiative transfer scheme)

* Compilation process has been completely overhauled to be more reliable and flexible

* Initial conditions are no longer hard coded, but are now set in user generated configuration files

* Command line options have been added to allow more flexibility when running the model, particularly for restarting canceled/finished simulations

* Modular structure for additional physics has been put in place and is used for the grey radiative transfer scheme 

* Numerous performance and debugging modes have been implemented in the code

* Previous MATLAB plotting routines have been adapted for Python. A number of new plotting options have been added to the Python code which were unavailable in the MATLAB code

* Output files now contain additional information about model settings and quantities related to the additions described above