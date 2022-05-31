WRF directory structure

```
cd $LUS/wrf/wrfbase
ls 
```
output: 

```
arch                 compile.sh            diffs     frame        phys                run
chem                 compile_wrfplus.log   doc       hydro        README              share
clean                compile_wrf.sh        dyn_em    inc          README.md           tarlibs.sh
compile              configure             dyn_nmm   LICENSE.txt  Registry            test
compile_plus_wrf.sh  configure.wrf         external  main         Registry_tmp.50648  tools
compile_real.log     configure.wrf.backup  fpe       Makefile     relink              wrftladj
```

Directories in order of importance and use:

| Directory | Contains |
| ------------- | ------------- |
| main | Main directory: The code execution begins here |
| dyn_em | Dynamics is solved here: Horizontal and vertical advection and calls to all physics routines which reside in the `phys` directory |
| phys | All physics (radiation, microphysics, PBL mixing, cumulus, land surface, and four-dimensional data assimilation (FDDA) are simulated here |
| chem  | All chemistry ((Dust emissions, turbulent mixing, and gravitational settling) related processes are simulated here. The advection of those variables are calculated in `dyn_em` because they follow the same frame work as water vapour and others |

# WRF main directory

```
cd main
ls

``
you'll find two types of files one with the suffix .F and another with .f90
the .F files belong to the original source code of WRF and .f90 files are created when we issue the compile command. This means that if you want to make any changes to the code of the model you should edit the .F files. Remember that when you issue the `clean` command all .f90 files are deleted and will be lost at the time of compilation.  
``
ls *.F
```

output:

```
convert_em.F  ideal_nmm.F       ndown_em.F  real_nmm.F  wrf_ESMFMod.F  wrf_SST_ESMF.F
ideal_em.F    module_wrf_top.F  real_em.F   tc_em.F     wrf.F
```

## WRF.F ($LUS/wrf/wrfbase/main)

read wrf.F: 
* wrf.F generates the wrf.exe file 

```
   USE module_wrf_top, only : wrf_init, wrf_dfi, wrf_run, wrf_finalize
```

this line means that it will use the file 'module_wrf_top.F' which resides in the same directory. 
from this module load only:
* **wrf_init** which initialized WRF (set up wrf model)
  * Subroutine located in main/module_wrf_top.F
  * Prepare the model for integration over the forecast duration. 
  * Read namelist.input and save namelist information into a local fortran structure for access in later parts of the code. 
  * Set start and stop times of the model run. 
  * Allocate memory for the domains. 
  * Configure the domains. 

* **wrf_dfi** which is the digital filter initialization if requested
* **wrf_run** WRF model time stepping. calls integrate()
* **wrf_finalize** WRF model clean up. This calls MPI_FINALIZE() for DM parallel runs

these four subroutines are called ???ensig0vndafa

### wrf_run ($LUS/wrf/wrfbase/main)
if the value is larger than 100 then `wrf: calling integrated` and `wrf: back from integrated` will be displayed on your screen otherwise if it is less than zero the script will call `integrate( head_grid )` only. 

bnmgvlivbvliygbiuybg
