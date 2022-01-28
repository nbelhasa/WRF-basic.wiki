# Background information 

Ideal vs. real cases are divided as follows:

**Ideal cases – initialization programs named “ideal.exe”**

1. **3d**

*  em_b_wave - baroclinic wave, 100 km 
*  em_convrad – convective radiation, 1 km
* em_fire – surface fire, 50 m
* em_heldsuarez – global case with polar filtering, 625 km
* em_les – large eddy simulation, 100 m
* em_quarter_ss - super cell, 2 km
* em_tropical_cyclone – hurricane, 15 km

2. **2d**

* em_grav2d_x – gravity current, 100 m
* em_hill2d_x – flow over a hill, 2 km
* em_seabreeze2d_x – water and land, 2 km, full physics
* em_squall2d_x – squall line, 250 m
* em_squall2d_y – transpose of above problem

3. **1d**

* em_scm_xy – single column model, 4 km, full physics

**Real data cases – initialization program named “real.exe”**

* em_real – examples from 4 to 30 km, full physics

***

**Both the real.exe program and ideal.exe programs share a large portion of source code to handle the following duties:**

* read data from the namelist
* allocate space for the requested domain, with model variables specified at run-time
* generate initial condition file


***

**The real-data case does some additional processing:**

* read meteorological and static input data from the WRF Preprocessing System (WPS)
* prepare soil fields for use in the model (usually, vertical interpolation to the required levels for the specified land surface scheme)
* check to verify that soil categories, land use, land mask, soil temperature, sea surface temperature are all consistent with each other
* multiple input time periods are processed to generate the lateral boundary conditions, which are required unless processing a global forecast
* 3d boundary data (u, v, potential temperature, vapor mixing ratio, total geopotential) are coupled with total column pressure


***
Real-data WRF cases use input data to the “real.exe” program provided by the WRF Preprocessing System (WPS), which was originally generated from a previously-run external analysis or forecast model (e.g., GFS).


***

The WRF/ directory contains:

| Directory | Contains |
| ------------- | ------------- |
| Makefile  | Top-level makefile |
| README    | General information about the WRF/ARW core |
| README.md | Important links and registration information |
| Registry/ | Directory for WRF Registry files |
| arch/     | Directory where compile options are gathered |
| chem/ | WRF chemistry, supported by NOAA/GSD |
| clean | script to clean created files and executables |
| compile | script for compiling the WRF code |
| configure | script to create the configure.wrf file for compiling |
| doc/ | Information on various functions of the model |
| dyn_em/ | Directory for ARW dynamics and numerics |
| dyn_nmm/ | Directory for NMM dynamics and numerics, supported by DTC |
| external/ | Directory that contains external packages, such as those for IO, time keeping and MPI |
| frame/ | Directory that contains modules for the WRF framework |
| hydro | WRF-hydro, supported by NCAR/RAL at https://ral.ucar.edu/projects/wrf_hydro/overview |
| inc/ | Directory that contains ‘include’ files |
| main/ | Directory for main routines, such as wrf.F, and all executables after compilation |
| phys/ | Directory for all physics modules |
| run/ | Directory where one may run WRF |
| share/ | Directory that contains mostly modules for the WRF mediation layer and WRF I/O |
| test/ | Directory that contains test case directories, may be used to run WRF |
| tools/ | Directory that contains tools for developers |
| var | WRF Data Assimilation |
| wrftladj | WRFPLUS |

# Static Geography Data

The WRF modeling system is able to create idealized simulations, though most users are interested in the real-data cases. To initiate a real-data case, the domain's physical location on the globe and the static information for that location must be created. This requires a data set that includes such fields as topography and land use catergories. 

```
cd /lus/scratch/$USER/wrf/wps/
cp -r /lus/home/nalshamsi/wrf/code/WPS_GEOG  /lus/home/$USER/wrf/code/
cp -r  /lus/home/$USER/wrf/code/WPS_GEOG .
```

edit the namelist file to match the one provided here:  **[namelist.wps](https://github.com/nbelhasa/WRF-basic/blob/main/namelist.wps)** 

```
vi namelist.wps
```


# Real-time Data

For real-data cases, the WRF model requires up-to-date meteorological information for both an initial condition and also for lateral boundary conditions. This meteorological data is traditionally a Grib file that is provided by a previously run external model or analysis. For a semi-operational set-up, the meteorological data is usually sourced from a global model, which permits locating the WRF model's domains anywhere on the globe.

The National Centers for Environmental Prediction (NCEP) run the Global Forecast System (GFS) model four times daily (initializations valid for 0000, 0600, 1200, and 1800 UTC). This is a global, isobaric, 0.5 degree latitude/longitude, forecast data set that is freely available, and is usually accessible +4h after the initialization time period.

Go back to your DATA directory and create a soft link to the data available (It is always a good idea to link your files instead of copying them). 

```
cd /lus/scratch/$USER/wrf/
mkdir DATA 
cd DATA/
ln -sf /lus/work/wrf/datainput/GFS5 inputGFS
```

# Running geogrid: Define model domains with geogrid

If you want to keep a log of the output use:
```
cd /lus/scratch/$USER/wrf/wps/
./geogrid.exe >& log.geogrid
```

or if you would like to see the output on the screen: 

```
cd /lus/scratch/$USER/wrf/wps/
./geogrid.exe
```

After running ./geogrid.exe you should get this message:

```
!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!
! Successful completion of geogrid. !
!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!
``` 

Three files should be created because we denied a nested domain in namelist.wps. nc files are produced because the option in i0_form_geogrid is 2 (netCDF). The metgrid program will expect netCDF format, so unless you have modified your code to allow other types, leave this at '2.': 
* geo_em.d01.nc : Domain 1 geogrid data
* geo_em.d02.nc : Domain 2 geogrid data
* geo_em.d03.nc : Domain 3 geogrid data

# Running ungrib: Extracting meteorological fields from GRIB files with ungrib

If you successfully created a geo_em* file for each domain, then you are ready to prepare to run ungrib. Start by linking in the input GFS data:

```
./link_grib.csh /lus/scratch/$USER/wrf/DATA/inputGFS
```

Then link to the correct Vtable (GFS, for this case):

```
ln -sf ungrib/Variable_Tables/Vtable.GFS Vtable
```

Then run the ungrib executable:

```
./ungrib.exe
```

After running ./ungrib.exe you should get this message:

```
!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!
!  Successful completion of ungrib.         !
!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!
``` 

You should now have files with the prefix "FILE" 


# Running metgrid: Horizontally interpolating meteorological data with metgrid

You are now ready to run metgrid: 

```
./metgrid.exe >& log.metgrid
```

You should now have files with the prefix met_em* for each of the time periods for which you are running.



# Running WRF

You are now ready to run WRF. Move into the WRF directory, and then into either the run/

```
cd /lus/scratch/nalshamsi/wrf/wrfbase/run
```

Before running the "real" program, you need to make all necessary changes to reflect your particular case to the namelist.input file. Once that is complete, you need to copy or link your met_em* files into the working directory:

```
ln -sf /lus/scratch/nalshamsi/wrf/wps/met_em* .
```

change the namelist.input: start and end year, month, day, hour 

```
vi namelist.input
```

```
 start_year                          = 2022, 2022, 2022, 2022,
 start_month                         = 01, 01, 01, 01,
 start_day                           = 06, 06, 06, 06,
 start_hour                          = 18, 18, 18, 18,
 start_minute                        = 00,   00,   00,   00,
 start_second                        = 00,   00,   00,   00,
 end_year                            = 2022, 2022, 2022, 2022,
 end_month                           = 01, 01, 01, 01,
 end_day                             = 09, 09, 09, 09,
 end_hour                            = 06, 06, 06, 06,
 end_minute                          = 00,   00,   00,   00,
 end_second                          = 00,   00,   00,   00,
 interval_seconds                    = 10800
 input_from_file                     = .true.,.true.,.true.,true.,
 history_interval                    = 60,  60,   60,  60,
 frames_per_outfile                  = 1, 1, 1, 1,
 restart                             = .false.,
 restart_interval                    = 14400,
 override_restart_timers             = .false.,
 write_hist_at_0h_rst                = .true.,
 io_form_history                     = 2
 io_form_restart                     = 2
 io_form_input                       = 2
 io_form_boundary                    = 2
 debug_level                         = 0
 /

 &domains
 time_step                           = 150,
 time_step_fract_num                 = 0,
 time_step_fract_den                 = 1,
 max_dom                             = 3,
 s_we                      = 1,       1,       1,       1,       1,
 e_we                      = 480, 640,  640,   586,   169,
 s_sn                      = 1,       1,       1,       1,       1,
 e_sn                      = 480, 640,  640,   2101,   166,
 s_vert                    = 1,       1,       1,       1,       1,
 e_vert                    = 57,      57,      57,      57,      57,
 dx                        = 27000,
 dy                        = 27000,
 grid_id                   = 1,       2,       3,       4,       5,
 parent_id                 = 0,       1,       2,       3,       4,
 i_parent_start            = 1,    232,   105,   55,    74,
 j_parent_start            = 1,    135,   186,   83,   152,
 parent_grid_ratio         = 1,    3,      3,    3,     3,     3,    3,
 parent_time_step_ratio    = 1,    3,      3,    3,     3,
 feedback                  = 0,
 smooth_option             = 0,
 num_metgrid_levels                  = 22,
 num_metgrid_soil_levels             = 4,

```

change the `num_metgrid_levels` from:

```
 num_metgrid_levels                  = 22,
```

to the line bellow to match metgrid levels produced earlier

```
 num_metgrid_levels                  = 34,

```


running real.exe requires the script real.pbs and wrf2.pbs. To obtain the scripts: 

```
cp /lus/home/nalshamsi/wrf/code/*pbs /lus/home/$USER/wrf/code/
cp /lus/home/$USER/wrf/code/*pbs .

```

You can now run the "real" program. The command for running this may vary depending on your system and the number of processors you have available, but it should be something similar to:

```
qsub real.pbs
```

to check the status:

```
qstat -a
```

Check the file `tail rsl.error.0000` if wrfbdy_d01 & wrfinput_d0* are not produced:

```
vi rsl.error.0000
```

If you see a "SUCCESS" in there, and you see a wrfbdy_d01 file, and wrfinput_d0* files for each of your domains, then the run was successful.

To run WRF, type something similar to:

```
qsub wrf2.pbs
```

check your rsl.out.* file. If it is empty then check `rsl.error.0000`. 
If this is successful, wrfout_d0* netCDF files are created in your directory.

```
ls -rtl wrfout_d0*
```
OUTPUT: A file is created for each timestep. If you chose to produce a 24-hour forecast for one domain then you will obtain 24 `wrfout_d01_*` files. 

| Timestep | # of domains | # of files| prefex |
| ------------- | ------------- | ------------- | ------------- |
| 24  | 1 | 24 | (24) wrfout_d01_* |
| 24  | 2 | 48 | (24) wrfout_d01_* & (24) wrfout_d02_* |
| 24  | 3 | 72 | (24) wrfout_d01_* & (24) wrfout_d02_* & (24) wrfout_d03_*|


```
-rw-r--r-- 1 nalshamsi nalshamsi 2405761996 Jan 28 06:07 wrfout_d01_2022-01-06_18:00:00
-rw-r--r-- 1 nalshamsi nalshamsi 4281218636 Jan 28 06:07 wrfout_d02_2022-01-06_18:00:00
-rw-r--r-- 1 nalshamsi nalshamsi 4281218500 Jan 28 06:08 wrfout_d03_2022-01-06_18:00:00
-rw-r--r-- 1 nalshamsi nalshamsi 2405761996 Jan 28 06:09 wrfout_d01_2022-01-06_19:00:00
-rw-r--r-- 1 nalshamsi nalshamsi 4281218636 Jan 28 06:10 wrfout_d02_2022-01-06_19:00:00
-rw-r--r-- 1 nalshamsi nalshamsi 4281218636 Jan 28 06:10 wrfout_d03_2022-01-06_19:00:00
-rw-r--r-- 1 nalshamsi nalshamsi 2405761860 Jan 28 06:11 wrfout_d01_2022-01-06_20:00:00
-rw-r--r-- 1 nalshamsi nalshamsi 4281218636 Jan 28 06:11 wrfout_d02_2022-01-06_20:00:00
-rw-r--r-- 1 nalshamsi nalshamsi 4281218636 Jan 28 06:12 wrfout_d03_2022-01-06_20:00:00
-rw-r--r-- 1 nalshamsi nalshamsi 2405761996 Jan 28 06:13 wrfout_d01_2022-01-06_21:00:00
-rw-r--r-- 1 nalshamsi nalshamsi 4281218636 Jan 28 06:13 wrfout_d02_2022-01-06_21:00:00
```

To view file `wrfout_d01_2022-01-06_18:00:00` execute the following command: 

```
ncview wrfout_d01_2022-01-06_18:00:00
```