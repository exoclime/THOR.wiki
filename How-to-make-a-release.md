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

    git pull dev master

fix merge conflicts.

Add the tag we want

    git tag -a v2.0.0-rc1 -m "THOR 2.0.0-rc1"  

Set up a remote that includes the exoclime user name

    git remote add publicrepo https://exoclime@github.com/exoclime/THOR.git

Push to THOR repository (you will need the keys to castle to do this)

    git push publicrepo master

Push the tags

    git push publicrepo v2.0.0-rc1

Go to the release repository, release tag, and make a new release based on that tag.

Viola!

