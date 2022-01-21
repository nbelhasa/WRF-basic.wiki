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
I prefer to create a separate directory for data
```
cd /lus/scratch/$USER/wrf/
mkdir DATA
cd DATA
cp -r  /lus/home/$USER/wrf/code/WPS_GEOG/ .
```
Change your directory

```
cd /lus/scratch/nalshamsi/wrf/wps/
```

The directory infomation is given to the geogrid program in the **namelist.wps** file in the &geogrid  section:

```
vi namelist.wps
```

change the line from 

```
 geog_data_path = '/glade/work/wrfhelp/WPS_GEOG/'
```

to 

```
 geog_data_path = '/lus/scratch/$USER/wrf/DATA/WPS_GEOG/WPS__GEOG/'
```


# Real-time Data

For real-data cases, the WRF model requires up-to-date meteorological information for both an initial condition and also for lateral boundary conditions. This meteorological data is traditionally a Grib file that is provided by a previously run external model or analysis. For a semi-operational set-up, the meteorological data is usually sourced from a global model, which permits locating the WRF model's domains anywhere on the globe.

The National Centers for Environmental Prediction (NCEP) run the Global Forecast System (GFS) model four times daily (initializations valid for 0000, 0600, 1200, and 1800 UTC). This is a global, isobaric, 0.5 degree latitude/longitude, forecast data set that is freely available, and is usually accessible +4h after the initialization time period.

Go back to your DATA directory and create a soft link to the data available (It is always a good idea to link your files instead of copying them). 

```
cd /lus/scratch/nalshamsi/wrf/DATA/
ln -sf /lus/work/wrf/datainput/GFS5 inputGFS
```

# Running WPS
## Change start_date and end_date

```
cd /lus/scratch/nalshamsi/wrf/wps/
```

Make any changes to the namelist.wps file, to reflect information for your particular run

To change the date and time, take a look at your data. You will notice that the data starts from 2022010618_* and ends with 2022011018_*

**2022010618 means:** Year = 2022 - Month = 01 - Day = 06 - Time = 18 h

**2022011018 means:** Year = 2022 - Month = 01 - Day = 10 - Time = 18 h


```
vi namelist.wps
```

based on the above you should change the lines from:

```
 start_date               = '2021-01-18_00:00:00', '2021-01-18_00:00:00', '2021-01-18_00:00:00',
                             '2021-01-18_00:00:00', '2021-01-18_00:00:00', '2021-01-18_00:00:00',
 end_date                 = '2021-01-22_00:00:00', '2021-01-22_00:00:00', '2021-01-22_00:00:00',
                             '2021-01-22_00:00:00', '2021-01-22_00:00:00', '2021-01-22_00:00:00',
```


to 
```
 start_date               = '2022-01-06_18:00:00', '2022-01-06_18:00:00', '2022-01-06_18:00:00',
                             '2022-01-06_18:00:00', '2022-01-06_18:00:00', '2022-01-06_18:00:00',
 end_date                 = '2022-01-09_18:00:00', '2022-01-09_18:00:00', '2022-01-09_18:00:00',
                             '2022-01-09_18:00:00', '2022-01-09_18:00:00', '2022-01-09_18:00:00',

```

## Change resolution and run geogrid
Before running geogrid, make sure that you have your geog_data_path set to the location where you put your geography static data. Once that is set, you can run geogrid.

| Parameter | Meaning |
| ------------- | ------------- |
| dx & dy | Grid distance (or grid resolution) in the x and y directions. This is given in meters for the Lambert, Polar, and Mercator projections.|
| ref_lat & ref_lon | Real values specifying the latitude and longitude of a location whose (i,j) location in the simulation is known. |
| truelat1 | A real value specifying the first true latitude for the Lambert conformal conic projection, or the true latitude for the polar stereographic projection, or the Mercator projection |
| truelat2 | A real value specifying the second true latitude for the Lambert conformal conic projection. ​|
| stand_lon| A real value specifying the longitude that is parallel with the y-axis in conic and azimuthal projections. ​|


from:

```
 dx                        = 9000,
 dy                        = 9000,
 map_proj                  = 'lambert'
 ref_lat                   = 25.64
 ref_lon                   = 48.64
 truelat1                  = 15.0
 truelat2                  = 45.0
 stand_lon                 = 48.641

```

to: 

```
 dx                        = 27000,
 dy                        = 27000,
 map_proj                  = 'lambert'
 ref_lat                   = 25.0
 ref_lon                   = 47.5
 truelat1                  = 15.0
 truelat2                  = 45.0
 stand_lon                 = 47.51

```







```
./geogrid.exe >& log.geogrid
```
