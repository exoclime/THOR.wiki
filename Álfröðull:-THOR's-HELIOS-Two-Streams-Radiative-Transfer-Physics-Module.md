THOR also comes with a Two Stream Radiative Transfer module on the development branch. 
This module, Alfrodull, lives in its own repository and can be used as a submodule for THOR.

# Getting the code

In the THOR repository, initialise and update the submodules:

    $ git submodule init
    $ git submodule update

This will clone Alfrodull to the latest version synchronised to THOR. Then, you can use the Alfrodull repository as a normal git repository. (run `git checkout master` if you want to go to the main development branch of Alfrodull).

# Compiling
Compile it as any THOR physics module, by setting it's path in `Makefile.conf`

# Running
TODO
# Configuration
TODO
