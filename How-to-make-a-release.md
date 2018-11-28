# How to release THOR   

## Prepare the release
Make a release branch on the development repository.
Prepare all the files in the way it should look on the release.

## Push it to the public THOR repository
Make a clone of the original repository (release version)

    git clone git@github.com:exoclime/THOR.git  

add the dev repository as another remote

    git remote add dev git@github.com:exoclime/THOR-dev.git

pull the dev repository branch

    git pull dev release

fix merge conflicts

push to THOR repository

    git push


TBD: 
tagging
push the tags
document the release (release notes)


Viola!

