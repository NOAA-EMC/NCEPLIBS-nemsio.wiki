Welcome to the NCEPLIBS-nemsio wiki!

## **NEMSIO library is a package to support input/output in NOAA Environmental Modeling System (NEMS)**

* Current NEMSIO can handle binary data and GRIB-1 data

* NEMSIO has serial version and MPI version

* We have three build/compiling scripts: (1) original scripts; (2) NCO EE2 unified scripts; (3) cmake scripts.

=====================================================================

The branch setup is mainly follow the gitflow method

  - **develop**

    This branch is for the development work that take the latest changes in source code. So, developers with any new changes or updates can be committed to this branch.

  - **master**

    This branch is to keep the stable and verified version that will be tagged. Once the development work in the develop branch accumulated and need to be passed to NCO or support new GFS development, the version will be merged into master branch. Tag will be made to master branch.

  - **ufs_release_v1.0**

   Now, this branch is used for the formal release branch. The name is in corresponding to the ufs release. cmake is used for UFS release.

  - Other branches 
    feature branch for specific development work.(e.g. spack-build; bug868 etc.)

 The changes in master branch has been merged into the ufs_release_v1.0. Therefore, all branches are on the same step.

===================================================================