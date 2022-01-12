# METplus Setup


`cd`


Create a directory called METplus-4.0.0_Tutorial.


`mkdir METplus-4.0.0_Tutorial`


`cd METplus-4.0.0_Tutorial`

CREATE DIRECTORIES FOR CONFIGURATION FILES AND OUTPUT DATA

`mkdir user_config`

`mkdir output`

OBTAIN THE TUTORIAL SETUP SCRIPT


`cp -r /lus/scratch/fisherh/METplus-tutorial/* .`


## Verify Environment Is Set Correctly (THE OUTPUT SHOULD BE THE SAME)

`cd /lus/home/$USER/METplus-tutorial`

`source /lus/home/$USER/METplus-tutorial/METplus-4.0.0_TutorialSetup.sh`

`which run_metplus.py`

 /lus/sw/.local/METplus-4.0.0/ush/run_metplus.py


Run the 'point_stat' command without any arguments


`point_stat`

This should display the usage information for the application.

        Model Evaluation Tools (METV10.0.0) 
        Usage: point_stat
                fcst_file
                obs_file
                config_file
                [-point_obs file]
                [-obs_valid_beg time]
                [-obs_valid_end time]
                [-outdir path]
                [-log file]
                [-v level]
                where   "fcst_file" is a gridded forecast file containing the field(s) to be verified (required).
                        "obs_file" is an observation file in NetCDF format containing the verifying point observations (required).
                        "config_file" is a PointStatConfig file containing the desired configuration settings (required).
                        "-point_obs file" specifies additional NetCDF point observation files to be used (optional).
                        "-obs_valid_beg time" in YYYYMMDD[_HH[MMSS]] sets the beginning of the matching time window (optional).
                        "-obs_valid_end time" in YYYYMMDD[_HH[MMSS]] sets the end of the matching time window (optional).
                        "-outdir path" overrides the default output directory (.) (optional).
                        "-log file" outputs log messages to the specified file (optional).
                        "-v level" overrides the default level of logging (2) (optional).


`echo ${METPLUS_TUTORIAL_DIR}`

                /home/metplus_user/METplus_Tutorial

`ls ${METPLUS_TUTORIAL_DIR} -1`

                METplus-4.0.0_TutorialSetup.sh
                output
                tutorial.conf
                user_config

`echo ${MET_BUILD_BASE}`

                /lus/sw/.local/met-10.0.0

`ls ${MET_BUILD_BASE} -1`

                bin
                share

`ls ${MET_BUILD_BASE}/bin -1`

                ascii2nc
                ensemble_stat
                gen_vx_mask
                gis_dump_dbf
                gis_dump_shp
                gis_dump_shx
                grid_diag
                grid_stat
                gsid2mpr
                gsidens2orank
                ioda2nc
                madis2nc
                mode
                mode_analysis
                mtd
                pb2nc
                pcp_combine
                plot_data_plane
                plot_point_obs
                point2grid
                point_stat
                regrid_data_plane
                rmw_analysis
                series_analysis
                shift_data_plane
                stat_analysis
                tc_dland
                tc_gen
                tc_pairs
                tc_rmw
                tc_stat
                wavelet_stat
                wwmca_plot
                wwmca_regrid

`echo ${METPLUS_BUILD_BASE}`

                /lus/sw/.local/METplus-4.0.0

`ls ${METPLUS_BUILD_BASE} -1`

                build_components
                ci
                docs
                environment.yml
                internal_tests
                manage_externals
                metplus
                parm
                produtil
                pyproject.toml
                README.md
                requirements.txt
                setup.py
                ush

`echo ${METPLUS_DATA}`

                /lus/scratch/fisherh/METplus_Data

`ls ${METPLUS_DATA} -1`
                met_test
                model_applications
                sample_data-medium_range-4.0.tgz
                sample_data-met_tool_wrapper-4.0.tgz
                sample_data-precipitation-4.0.tgz
                sample_data-s2s-4.0.tgz


# Running METplus
Review the Example.conf configuration file

`less ${METPLUS_BUILD_BASE}/parm/use_cases/met_tool_wrapper/Example/Example.conf`

Call the run_metplus.py script again, this time passing in the Example.conf configuration file and the tutorial.conf configuration file. You should see logs output to the screen.

```
run_metplus.py \
${METPLUS_BUILD_BASE}/parm/use_cases/met_tool_wrapper/Example/Example.conf \
${METPLUS_TUTORIAL_DIR}/tutorial.conf
```

The last line should look something like this :

`01/12 07:12:44.312 metplus (met_util.py:212) INFO: METplus has successfully finished running.`

Now run METplus passing in the Example.conf and tutorial.conf files from the previous run AND an explicit override of the OUTPUT_BASE variable

```
run_metplus.py \
${METPLUS_BUILD_BASE}/parm/use_cases/met_tool_wrapper/Example/Example.conf \
${METPLUS_TUTORIAL_DIR}/tutorial.conf \
config.OUTPUT_BASE=${METPLUS_TUTORIAL_DIR}/output/changed
```

Check the directory that corresponds to the config.OUTPUT_BASE value that you set in the command line override. 

```
ls ${METPLUS_TUTORIAL_DIR}/output/changed
```

`logs .......   metplus_final.conf    .......  tmp`

# Plot-Data-Plane
The Plot-Data-Plane tool reads a single 2-dimensional field of gridded data from the specified input file and writes a PostScript output file containing a spatial plot of the data. It plots the data using a configurable color table that is automatically rescaled to the range of values found by default.

```
plot_data_plane
```


OUTPUT: 


```
*** Model Evaluation Tools (METV10.0.0) ***

Usage: plot_data_plane
        input_filename
        output_filename
        field_string
        [-color_table color_table_name]
        [-plot_range min max]
        [-title title_string]
        [-log file]
        [-v level]

        where   "input_filename" is the name of a  gridded data file to be plotted (required).
                "output_filename" is the name of the output PostScript file to be written (required).
                "field_string" defines the data to be plotted from the input file (required).
                "-color_table color_table_name" overrides the default color table ("colortables/met_default.ctable") (optional).
                "-plot_range min max" defines the range of the data to be plotted (optional).
                "-title title_string" specifies the plot title string (optional).
                "-log file" outputs log messages to the specified file (optional).
                "-v level" overrides the default level of logging (2) (optional).

```

Start by creating a directory for our Plot-Data-Plane output:

```
mkdir -p ${METPLUS_TUTORIAL_DIR}/output/met_output/plot_data_plane
```

```
cd ${METPLUS_TUTORIAL_DIR}/output/met_output/plot_data_plane
```

Next, run Plot-Data-Plane to plot 2-meter temperature from a GRIB1 input file:

```
plot_data_plane \
${METPLUS_DATA}/met_test/data/sample_fcst/2005080700/wrfprs_ruc13_12.tm00_G212 \
${METPLUS_TUTORIAL_DIR}/output/met_output/plot_data_plane/wrfprs_TMP_2m.ps \
'name = "TMP"; level = "Z2";'
```

**OUTPUT:**
The default verbosity level of 2 only prints log messages about input and output files.

```
DEBUG 1: Opening data file: /lus/scratch/fisherh/METplus_Data/met_test/data/sample_fcst/2005080700/wrfprs_ruc13_12.tm00_G212
DEBUG 1: Creating postscript file: /lus/home/$USER/METplus-tutorial/output/met_output/plot_data_plane/wrfprs_TMP_2m.ps

```

Next, re-run at verbosity level 4 to see more detailed log message about the grid being read, timing information, and the range of the data values:

```
plot_data_plane \
${METPLUS_DATA}/met_test/data/sample_fcst/2005080700/wrfprs_ruc13_12.tm00_G212 \
${METPLUS_TUTORIAL_DIR}/output/met_output/plot_data_plane/wrfprs_TMP_2m.ps \
'name = "TMP"; level = "Z2";' -v 4
```

It is a great idea to inspect the log messages to sanity check the metadata

Next, open the PostScript output file. On some machines, the ghostview utility (or common gv alias) can display PostScript files. On other, the display command works well. On Macs, simply run open. The example below uses gv which is available in the METplus AMI: **THIS DOESNT WORK ON ATMOSPHERE SO YOU CAN SKIP THIS STEP**

```
gv ${METPLUS_TUTORIAL_DIR}/output/met_output/plot_data_plane/wrfprs_TMP_2m.ps
```

# Plot NetCDF Data

Run Plot-Data-Plane to plot quantitative precipitation estimate (QPE) data from a CF-compliant NetCDF file. First run ncdump -h to take a look at the header:

```
ncdump -h \
${METPLUS_DATA}/model_applications/precipitation/QPE_Data/20170510/qpe_2017051005.nc
```

**OUTPUT:** Note the following from the header:

```
dimensions:
        time = 1 ;
        y = 689 ;
        x = 1073 ;
variables:
        float P06M_NONE(time, y, x) ;

```

The variable P06M_NONE has 3 dimensions. but the time dimension only has length 1. Therefore, setting level = "(0,`*`,`*`)"; should do the trick. Also note that the global Conventions attribute identifies this file as being CF-compliant. Let's plot it, this time adding a title:

```
plot_data_plane \
${METPLUS_DATA}/model_applications/precipitation/QPE_Data/20170510/qpe_2017051005.nc \
${METPLUS_TUTORIAL_DIR}/output/met_output/plot_data_plane/qpe_2017051005.ps \
'name = "P06M_NONE"; level = "(0,*,*)";' -title "Precipitation Forecast" -v 4
```

**OUTPUT:** Running at verbosity level 4, we see the range of values:

```
DEBUG 1: Opening data file: /lus/scratch/fisherh/METplus_Data/model_applications/precipitation/QPE_Data/20170510/qpe_2017051005.nc
DEBUG 4: Met2dDataFileFactory::new_met_2d_data_file() -> created new Met2dDataFile object of type "FileType_NcCF".
DEBUG 4: NcCfFile::open() -> parsing units for the time variable "minutes since 2017-05-10T05:00:00Z"
DEBUG 4: parse_cf_time_string() -> parsed NetCDF CF convention time unit string "minutes since 2017-05-10T05:00:00Z"
DEBUG 4:                 as a reference time of 20170510_050000 and 60 second(s) per time step.
DEBUG 4: get_nc_data(NcVar *, double *) add_offset = 0, scale_factor=1, cell_count=1, is_unsigned_value: 0
DEBUG 4: apply_scale_factor(double) unpacked data: count=0 out of 1. FillValue(int)=-9999 data range [0 - 0] raw data: [0 - 0] Positive count: 0
DEBUG 4: NcCfFile::open() -> could not extract init time from the "forecast_reference_time" variable.
DEBUG 4: NcCfFile::open() -> could not extract init time from file name.
DEBUG 4: VarInfoFactory::new_var_info() -> created new VarInfo object of type "FileType_NcCF".
DEBUG 4: NcCfFile::getData() -> setting the unset init time to the valid time of 20170510_050000.
DEBUG 4:
DEBUG 4: Data plane information:
DEBUG 4:       plane min: 0
DEBUG 4:       plane max: 101.086
DEBUG 4:      valid time: 20170510_050000
DEBUG 4:       lead time: 000000
DEBUG 4:       init time: 20170510_050000
DEBUG 4:      accum time: 000000
DEBUG 4:
DEBUG 1: Creating postscript file: /lus/home/nalshamsi/METplus-tutorial/output/met_output/plot_data_plane/qpe_2017051005.ps
DEBUG 4: draw_map() -> Plotting map data file: /lus/sw/.local/met-10.0.0/share/met/map/country_data
DEBUG 4: draw_map() -> Plotting map data file: /lus/sw/.local/met-10.0.0/share/met/map/usa_state_data
DEBUG 4: draw_map() -> Plotting map data file: /lus/sw/.local/met-10.0.0/share/met/map/major_lakes_data

```

