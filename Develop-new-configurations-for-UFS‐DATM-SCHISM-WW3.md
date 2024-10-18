*** 
**WARNING**: THIS PAGE IS CURRENTLY IN ACTIVE DEVELOPMENT. USE THESE INSTRUCTIONS WITH CAUTION AT THIS TIME. CHECK BACK IN FOR A FINALIZED VERSION. 

***

UFS-Coastal is  a modeling framework for coupled coastal applications and regional prediction systems, contains coupled model components that link the atmospheric, ocean and terrestrial realms under one common framework, contains data components and an ESMF/NUOPC based mediator component, includes two types of components: 1) 1-way and 2-way coupled model components (coupled via the mediator);
2) Data component that pass forcing data, as required, to the model components.

#  UFS‐DATM+SCHISM+WW3
[UFS-Coastal](https://github.com/oceanmodeling/ufs-weather-model)          

## To download the application use the “git” command:

`git clone --recurse-submodules https://github.com/oceanmodeling/ufs-weather-model`
                   (`git clone --recurse-submodules https://github.com/oceanmodeling/ufs-weather-model.git -b feature/coastal_app`)

![image](https://github.com/user-attachments/assets/4845de0f-42bb-4166-a07e-0e7bb8c5656d)

* This command will download UFS-Coastal and all its components into the directory “ufs-weather-model”
* Pay attention to the “--recursive” option in the git command as it is required to successfully download model components that are defined as “submodules” in the application
* Omitting this option will result in empty directories in “ufs-weather-model” for all the submodules

To update the UFS-coastal in the folder of ufs-weather-model by using `git pull`

If the user wants UFS-Coastal to be installed locally using another name, the above “git” command can be modified as:
git clone --recursive https://github.com/oceanmodeling/ufs-weather-model.git other_name
where “other_name” is the directory name to download (clone) the application to (this does not affect how ufs-coastal is being used)

## Prerequisites
 The application is exclusively designed to use the [spack-stack](https://github.com/JCSDA/spack-stack/tree/release/1.5.1) framework
spack-stack needs to be installed in the HPC cluster, desktop or any other platform before UFS-Coastal can be used
spack-stack installs all library dependencies and the “[Lmod](https://lmod.readthedocs.io/en/latest/)” module environment system that is used to load the required libraries for UFS-Coastal (spack-stack is not limited for UFS-Coastal usage only)
One or both of the supported compiler options (GNU, Intel) should be available in the host operating system (OS)
It is recommended that recent versions of GNU or Intel compilers are used
The UFS-Coastal team has extensively tested UFS-Coastal and its model components using different versions of the supported compilers. Issues were resolved and updates were pushed to model component GitHub repos – testing is always an ongoing process for the application
A working MPI (Message Passing Interface) installation. Some common MPI libraries are: [OpenMPI](https://www.open-mpi.org/), [mpich](https://www.mpich.org/), [mvapich](https://mvapich.cse.ohio-state.edu/), [impi](https://www.intel.com/content/www/us/en/developer/tools/oneapi/mpi-library.html#gs.557xlf)
The MPI should be compatible with the compilers used (usually different versions of the libraries are installed in the host OS) – important 
Recent versions of [git](https://git-scm.com/) and [git-tools](https://git-scm.com/downloads/guis)

### Compilers
[GNU](https://gcc.gnu.org/) family of compilers
Version 8.x and above is recommended
[Intel](https://www.intel.com/content/www/us/en/developer/tools/oneapi/dpc-compiler.html#gs.55b9cs) family of compilers
Version 19.x and above is recommended

### Platforms
Since the UFS Coastal is developed as a fork of the UFS Weather Model, the same platforms supported by the UFS Weather Model ([see list of suported platforms](https://ufs-weather-model.readthedocs.io/en/latest/CodeOverview.html#supported-platforms-and-compilers-for-running-the-ufs-weather-model)) is also used by the UFS Coastal.

Supported are all [Tier 1](https://spack-stack.readthedocs.io/en/latest/PreConfiguredSites.html) HPC clusters (cloud clusters included)

Modulefiles for preconfigured platforms are located in modulefiles/ufs_<platform>.<compiler>. For example, to load the modules from the ufs-coastal directory on MSU’s Hercules:

`cd ufs-coastal`
`module use modulefiles`
`module load ufs_hercules.intel`


## Build System Interface
[CMake](https://cmake.org/) is used to drive the build (compilation) process
Built-in cmake modules have been developed to drive all “application” based compilations
The cmake modules are continually being updated to include all options available in model components (the goal is to be able to use the component(s) under a variety of different configurations)
[Bash](https://www.gnu.org/software/bash/) scripting is used in the top level to drive the CMake build process and the configuration of a specific application supported in UFS-Coastal
The ufs-weather-model/tests/rt.sh script is used to compile and run a regression test case (pre-configured test cases)
The ufs-weather-model/tests/compile.sh script can be used to only compile the UFS-weather-model executable.

User is responsible to setup and configure all model components for the target application 


## Use-case workflows

# Use case: I want to start with an existing DATM+SCHISM+WW3 RT but swap out for my own atm data and mesh: 


After cloning the UFS-Coastal, go to the test folder: 
`cd ufs-weather-model/tests/`

Modified the rt.sh in the folder:` DISKNM=/work/noaa/nems/tufuk/RT`
Set the output folder to your own folder `dprefix=/work2/noaa/nos-surge/yunfangs/demo`

![image](https://github.com/user-attachments/assets/cdb04e8e-2d50-4a09-a27a-71b588f78ae0)


To run the regression test 

`./rt.sh -a nos-surge  -l rt_coastal.conf -c -k -n "coastal_ike_shinnecock_atm2sch2ww3 intel"`


![image](https://github.com/user-attachments/assets/36e2174d-0651-40e8-a921-a9a0ed9f7635)


The executable file
`fv3.exe`

For UFS-coastall, it will have same executable for different configuration

The run directory

/work/noaa/nosofs/pvelissa/ufs-coastal_tests/stmp/pvelissa/FV3_RT/rt_414440/coastal_ike_shinnecock_atm2sch_intel

Orion-login-3[58] yunfangs$ pwd
`/work/noaa/nosofs/pvelissa/ufs-coastal_tests/stmp/pvelissa/FV3_RT/rt_414440/coastal_ike_shinnecock_atm2sch_intel/outputs`
`Orion-login-3[59] yunfangs$ ls -ls -h`
`total 8.9M`
`272K -rw-r--r-- 1 pvelissa nosofs 271K Jul 14 11:00 coriolis.out`
   `0 -rw-r--r-- 1 pvelissa nosofs    0 Jul 14 11:00 fatal.error`
   `0 -rw-r--r-- 1 pvelissa nosofs    0 Jul 14 11:00 flux.out`
 `92K -rw-r--r-- 1 pvelissa nosofs  91K Jul 14 11:00 global_to_local.prop`
`104K -rw-r--r-- 1 pvelissa nosofs 104K Jul 14 11:00 JCG.out`
`436K -rw-r--r-- 1 pvelissa nosofs 434K Jul 14 11:00 local_to_global_000000`
`428K -rw-r--r-- 1 pvelissa nosofs 428K Jul 14 11:00 local_to_global_000001`
`416K -rw-r--r-- 1 pvelissa nosofs 416K Jul 14 11:00 local_to_global_000002`
`176K -rw-r--r-- 1 pvelissa nosofs 176K Jul 14 11:00 mirror.out`
`4.0K -rw-r--r-- 1 pvelissa nosofs  109 Jul 14 11:00 nonfatal_000000`
`4.0K -rw-r--r-- 1 pvelissa nosofs  109 Jul 14 11:00 nonfatal_000001`
`4.0K -rw-r--r-- 1 pvelissa nosofs  109 Jul 14 11:00 nonfatal_000002`
`8.0K -rw-r--r-- 1 pvelissa nosofs 6.5K Jul 14 11:00 param.out.nml`
`2.4M -rw-r--r-- 1 pvelissa nosofs 2.4M Jul 14 11:00 schout_000000_1.nc`
`4.0K -rw-r--r-- 1 pvelissa nosofs 4.0K Jul 14 11:00 schout_000000_2.nc`
`2.4M -rw-r--r-- 1 pvelissa nosofs 2.4M Jul 14 11:00 schout_000001_1.nc`
`4.0K -rw-r--r-- 1 pvelissa nosofs 4.0K Jul 14 11:00 schout_000001_2.nc`
`2.3M -rw-r--r-- 1 pvelissa nosofs 2.3M Jul 14 11:00 schout_000002_1.nc`
`4.0K -rw-r--r-- 1 pvelissa nosofs 4.0K Jul 14 11:00 schout_000002_2.nc`
   `0 -rw-r--r-- 1 pvelissa nosofs    0 Jul 14 11:00 subcycling.out`
`4.0K -rw-r--r-- 1 pvelissa nosofs  201 Jul 14 11:00 total.out`
 `28K -rw-r--r-- 1 pvelissa nosofs  27K Jul 14 11:00 total_TR.out`

The baseline directory
`/work/noaa/nosofs/pvelissa/ufs-coastal_tests/stmp/pvelissa/FV3_RT/REGRESSION_TEST/coastal_ike_shinnecock_atm2sch_intel/outputs`
`Orion-login-3[126] yunfangs$ ls -ls -h /work/noaa/nosofs/pvelissa/ufs-coastal_tests/stmp/pvelissa/FV3_RT/REGRESSION_TEST/coastal_ike_shinnecock_atm2sch_intel/outputs`
total 7.0M
2.4M -rw-r--r-- 1 pvelissa nosofs 2.4M Jul 14 11:02 schout_000000_1.nc
4.0K -rw-r--r-- 1 pvelissa nosofs 4.0K Jul 14 11:02 schout_000000_2.nc
2.4M -rw-r--r-- 1 pvelissa nosofs 2.4M Jul 14 11:02 schout_000001_1.nc
4.0K -rw-r--r-- 1 pvelissa nosofs 4.0K Jul 14 11:02 schout_000001_2.nc
2.3M -rw-r--r-- 1 pvelissa nosofs 2.3M Jul 14 11:02 schout_000002_1.nc
4.0K -rw-r--r-- 1 pvelissa nosofs 4.0K Jul 14 11:02 schout_000002_2.nc

In UFS-weather, It will find in the common location 
The directory is created once in the regression test, by using “-c” to create a baseline in the directory
, this baseline is for intel that will change for gnu and different for different platform


# Use case: I want to creating a new configuration using compile.sh (datm+schism+ww3)

To compile the source codes:

`./compile.sh "hercules" "-DAPP=CSTLS  -DNO_PARMETIS=OFF -DOLDIO=ON" coastal intel NO NO`
