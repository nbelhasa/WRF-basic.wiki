# Setting up your environment

Create a directory in WORK

```
cd /lus/work/$USER/wrf
mkdir da
```

Copy the script to your home directory (for safe keeping) and work directory

```
cp -rf /lus/home/nalshamsi/wrf/da /lus/home/$USER/wrf/da
cp -rf /lus/home/$USER/wrf/da/* .
```

Create a directory in scratch for all output files

```
mkdir /lus/scratch/$USER/wrf/da_out
```

# Edit your scripts

Remember that your current location is: **/lus/work/$USER/wrf/da**

Output file location: **/lus/scratch/$USER/wrf/da_out**

start off by editing the following scripts: 

* UAE_metgrid_cycle_job.pbs
* metgridflex_case.pl
* UAE_wrfda_submit.tcsh
* UAE_wrfda_job.pbs
* wrf3dvarflex_case.pl


## For both metgridflex_case.pl and wrf3dvarflex_case.pl 

You will need to change the path in **_line 15 to 17_**: 

```
$HOMEDIR = "/lus/work/$USER/wrf";
$JOBDIR = "$HOMEDIR/da";
$RUNDIR_B  ="/lus/scratch/$USER/wrf/da_out";
```

Then move on to **_line 28_** which controls the forecast length. For example, 12 is a 12-hour forecast while 72 is a 3-day forecast

```
$FCST_LENGTH = 72 if (! $FCST_LENGTH);
```

If you change the forecast length you'll need to match the boundary conditions to your current selection. If you decide to produce a 12-hour forecast then BC_INT should be 3600. Similarly, a 3-day forecast requires BC_INT to be set to 10800

```
$BC_INT = 10800
```

## For both UAE_wrfda_job.pbs and UAE_metgrid_cycle_job.pbs 

Change the path and date to your current directory and choose your run date and time YYYYMMDDHH. For example: 

```
/lus/work/$USER/wrf/da/metgridflex_case.pl cycle 2022071500
```

## For UAE_wrfda_submit.tcsh

Change the path and date to your current directory

# Execute

To produce WRF WPS: 

```
qsub UAE_metgrid_cycle_job.pbs

```

This should produce output files in the following path

```
cd /lus/scratch/$USER/wrf/da_out/cycle/2022072700/WRF_WPS
./ungrib.exe
./metgrid.exe
```

The next step is to produce WRF_3DVAR, WRF_REAL, WRF_FCST, wrfinput* & wrfbdy*

```
cd /lus/work/$USER/wrf/da
./UAE_wrfda_submit.tcsh
```



