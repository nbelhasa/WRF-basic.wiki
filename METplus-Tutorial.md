https://dtcenter.org/metplus-practical-session-guide-version-4-0/session-1-metplus-setupgrid-grid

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

## Plot NetCDF Data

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
DEBUG 1: Creating postscript file: /lus/home/$USER/METplus-tutorial/output/met_output/plot_data_plane/qpe_2017051005.ps
DEBUG 4: draw_map() -> Plotting map data file: /lus/sw/.local/met-10.0.0/share/met/map/country_data
DEBUG 4: draw_map() -> Plotting map data file: /lus/sw/.local/met-10.0.0/share/met/map/usa_state_data
DEBUG 4: draw_map() -> Plotting map data file: /lus/sw/.local/met-10.0.0/share/met/map/major_lakes_data

```

The next example extracts specific time string from a precipitation analysis dataset:

```
ncdump -h \
${METPLUS_DATA}/model_applications/precipitation/StageIV/2017050912_st4.nc
```

**OUTPUT:** Note the following from the header:

```
dimensions:
    time = 4 ;
    y = 428 ;
    x = 614 ;
    time1 = 1 ;
variables:
    float P06M_NONE(time, y, x) ;
```

Let's request specific time string, specify a title, and use the same plotting range as above, rather than defaulting to the range of input data values.

```
plot_data_plane \
${METPLUS_DATA}/model_applications/precipitation/StageIV/2017050912_st4.nc \
${METPLUS_TUTORIAL_DIR}/output/met_output/plot_data_plane/2017050912_st4.ps \
'name = "P06M_NONE"; level = "(20170510_06,*,*)";' \
-plot_range 0 101.086 -title "Precipitation Analysis"
```

**OUTPUT:** You should see the following:

```
DEBUG 1: Opening data file: /lus/scratch/fisherh/METplus_Data/model_applications/precipitation/StageIV/2017050912_st4.nc
DEBUG 1: Creating postscript file: /lus/home/nalshamsi/METplus-tutorial/output/met_output/plot_data_plane/2017050912_st4.ps
```

Lastly, let's plot output a NetCDF mask file that was created by an earlier version of MET's Gen-Vx-Mask tool.

```
ncdump -h ${METPLUS_DATA}/met_test/data/poly/NCEP_masks/NCEP_Regions.nc
```

**OUTPUT:** We will plot the NCEP_Region_ID variable with only 2 dimensions:

```
variables:
        float lat(lat, lon) ;
```

Let's specify a different color table rather than using the default one.

```
plot_data_plane \
${METPLUS_DATA}/met_test/data/poly/NCEP_masks/NCEP_Regions.nc \
${METPLUS_TUTORIAL_DIR}/output/met_output/plot_data_plane/NCEP_Regions.ps \
'name = "NCEP_Region_ID"; level = "(*,*)";' \
-color_table $MET_BUILD_BASE/share/met/colortables/NCL_colortables/rainbow.ctable
```

**OUTPUT:** You should see the following:

```
DEBUG 1: Opening data file: /lus/scratch/fisherh/METplus_Data/met_test/data/poly/NCEP_masks/NCEP_Regions.nc
DEBUG 1: Creating postscript file: /lus/home/$USER/METplus-tutorial/output/met_output/plot_data_plane/NCEP_Regions.ps
```

Let's run the simplest of examples using sample data included with the MET release. The first step is to confirm that python script runs by itself, outside of MET.

```
python3 ${METPLUS_DATA}/met_test/scripts/python/read_ascii_numpy.py \
${METPLUS_DATA}/met_test/data/python/fcst.txt Forecast
```

This sample read_ascii_numpy.py script reads data from the input fcst.txt ASCII file and gives it a name, Forecast. Always run new python scripts on the command line first to confirm there aren't any syntax errors in the script itself. 

Next, let's run Plot-Data-Plane using this python script to define the input data. As described in The Field String, this is done with the name configuration string and the level string does not apply.

```
plot_data_plane \
PYTHON_NUMPY \
${METPLUS_TUTORIAL_DIR}/output/met_output/plot_data_plane/python_fcst.ps \
'name = "${METPLUS_DATA}/met_test/scripts/python/read_ascii_numpy.py ${METPLUS_DATA}/met_test/data/python/fcst.txt Forecast";'
```

**OUTPUT:** You should see the following:

```
DEBUG 1: Opening data file: PYTHON_NUMPY
Input File: '/lus/scratch/fisherh/METplus_Data/met_test/data/python/fcst.txt'
Data Name : 'Forecast'
Data Shape: (129, 185)
Data Type:  dtype('float64')
Attributes: {'valid': '20050807_120000', 'init': '20050807_000000', 'lead': '120000', 'accum': '120000', 'name': 'Forecast', 'long_name': 'Forecast_word', 'level': 'Surface', 'units': 'None', 'grid': {'type': 'Lambert Conformal', 'hemisphere': 'N', 'name': 'FooGrid', 'scale_lat_1': 25.0, 'scale_lat_2': 25.0, 'lat_pin': 12.19, 'lon_pin': -135.459, 'x_pin': 0.0, 'y_pin': 0.0, 'lon_orient': -95.0, 'd_km': 40.635, 'r_km': 6371.2, 'nx': 185, 'ny': 129}}
DEBUG 1: Creating postscript file: /lus/home/nalshamsi/METplus-tutorial/output/met_output/plot_data_plane/python_fcst.ps
```

Since there is no input_filename to be specified as the first required argument for Plot-Data-Plane, we provide the constant string PYTHON_NUMPY in that spot. This triggers Plot-Data-Plane to interpret the field string as a python embedding script to be run. Specifying PYTHON_XARRAY also works but requires slightly different conventions in the python embedding script.

The following command just uses that version of python that is already present in your path:

```
export MET_PYTHON_EXE=`which python3`
```

Rerunning the command from above should produce the same result, but if you look closely at the log messages, you'll see that your custom python version writes a temporary file, and MET's compile time python version reads data from it.

```
plot_data_plane \
PYTHON_NUMPY \
${METPLUS_TUTORIAL_DIR}/output/met_output/plot_data_plane/python_fcst.ps \
'name = "${METPLUS_DATA}/met_test/scripts/python/read_ascii_numpy.py ${METPLUS_DATA}/met_test/data/python/fcst.txt Forecast";'
```

# PCP-COMBINE

The PCP-Combine tool is used (if needed) to add, subtract, or sum accumulated precipitation from several gridded data files into a single NetCDF file containing the desired accumulation period. Its NetCDF output may be used as input to the MET statistics tools. PCP-Combine may be configured to combine any gridded data field you'd like. However, all gridded data files being combined must have already been placed on a common grid. The copygb utility is recommended for re-gridding GRIB files. In addition, the PCP-Combine tool will only sum model files with the same initialization time unless it is configured to ignore the initialization time.

```
pcp_combine
```

**OUTPUT:** You should see the following:

```
*** Model Evaluation Tools (METV10.0.0) ***

Usage: pcp_combine
        [-sum] sum_args |
        -add input_files |
        -subtract input_files |
        -derive stat_list input_files
        out_file
        [-field string]
        [-name list]
        [-vld_thresh n]
        [-log file]
        [-v level]
        [-compress level]

        where   "-sum sum_args" indicates that data from multiple files should be summed up using the arguments provided.
                "-add input_files" indicates that data from one or more input files should be added together.
                "-subtract input_files" indicates that data from exactly two input files should be subtracted.
                "-derive stat_list input_files" indicates that the comma-separated list of statistics in "stat_list"
                (sum, min, max, range, mean, stdev, vld_count) should be derived from one or more input files.
                "out_file" is the name of the output NetCDF file to be written (required).
                "-field string" may be used multiple times to define the data to be processed (optional).
                "-name list" is a comma-separated list of output variable names to be written to the "out_file" (optional).
                "-vld_thresh" overrides the default required ratio of valid data (1) (optional).
                "-log file" write log messages to the specified file (optional).
                "-v level" overrides the default level of logging (2) (optional).
                "-compress level" overrides the compression level of NetCDF variable (0) (optional).

        SUM_ARGS:
                init_time
                in_accum
                valid_time
                out_accum
                [-pcpdir path]
                [-pcprx reg_exp]

                where   "init_time" is the initialization time of the input data files in YYYYMMDD[_HH[MMSS]] format (required).
                        "in_accum" is the accumulation interval of the input data files in HH[MMSS] format (required).
                        "valid_time" is the desired output valid time in YYYYMMDD[_HH[MMSS]] format (required).
                        "out_accum" is the desired output accumulation interval in HH[MMSS] format (required).
                        "-pcpdir path" is used one or more times to override the default search directory (.) and allows wildcards (optional).
                        "-pcprx reg_exp" overrides the default regular expression for input file naming convention (.*) (optional).

                Note:   Specifying "-sum" is not required since it is the default behavior.
                        Note: Set "init_time" to 00000000_000000 when summing observation files.

        INPUT_FILES:
                file_1 config_str_1 ... file_n config_str_n |
                file_1 ... file_n |
                input_file_list

                where   "file_i" is the name of the i-th input gridded data file.
                        "config_str_i" is the field to be extracted from the i-th gridded data file.
                        "input_file_list" is an ASCII file containing a list of gridded data files.

                Note:   For "-subtract", exactly 2 input files must be specified.
                Note:   The "-field" option is required unless a "config_str" is specified for each input file.
                Note:   The "config_str" and "-field" strings may be set to a timestring in HH[MMSS] format
                        for accumulated precipitation or a full configuration string.

```

Start by making an output directory for PCP-Combine and changing directories:

```
mkdir -p ${METPLUS_TUTORIAL_DIR}/output/met_output/pcp_combine
cd ${METPLUS_TUTORIAL_DIR}/output/met_output/pcp_combine
```

Now let's run PCP-Combine twice using some sample data that's included with the MET tarball:

```
pcp_combine \
-sum 20050807_000000 3 20050807_120000 12 \
sample_fcst_12L_2005080712V_12A.nc \
-pcpdir ${METPLUS_DATA}/met_test/data/sample_fcst/2005080700
```

**OUTPUT:** You should see the following:

```
DEBUG 2: Performing sum command: Init/In_Accum/Valid/Out_Accum Times = 20050807_000000/030000/20050807_120000/120000
DEBUG 2: Searching for 4 files with accumulation times of 030000 to sum to a total accumulation time of 120000.
DEBUG 1: [1] File /lus/scratch/fisherh/METplus_Data/met_test/data/sample_fcst/2005080700/wrfprs_ruc13_12.tm00_G212 matches valid time of 20050807_120000
DEBUG 1: [2] File /lus/scratch/fisherh/METplus_Data/met_test/data/sample_fcst/2005080700/wrfprs_ruc13_09.tm00_G212 matches valid time of 20050807_090000
DEBUG 1: [3] File /lus/scratch/fisherh/METplus_Data/met_test/data/sample_fcst/2005080700/wrfprs_ruc13_06.tm00_G212 matches valid time of 20050807_060000
DEBUG 1: [4] File /lus/scratch/fisherh/METplus_Data/met_test/data/sample_fcst/2005080700/wrfprs_ruc13_03.tm00_G212 matches valid time of 20050807_030000
DEBUG 1: [1] Reading input file: /lus/scratch/fisherh/METplus_Data/met_test/data/sample_fcst/2005080700/wrfprs_ruc13_12.tm00_G212
DEBUG 1: Reading data (name="APCP"; level="A030000";) from input file: /lus/scratch/fisherh/METplus_Data/met_test/data/sample_fcst/2005080700/wrfprs_ruc13_12.tm00_G212
DEBUG 1: [2] Reading input file: /lus/scratch/fisherh/METplus_Data/met_test/data/sample_fcst/2005080700/wrfprs_ruc13_09.tm00_G212
DEBUG 1: Reading data (name="APCP"; level="A030000";) from input file: /lus/scratch/fisherh/METplus_Data/met_test/data/sample_fcst/2005080700/wrfprs_ruc13_09.tm00_G212
DEBUG 1: [3] Reading input file: /lus/scratch/fisherh/METplus_Data/met_test/data/sample_fcst/2005080700/wrfprs_ruc13_06.tm00_G212
DEBUG 1: Reading data (name="APCP"; level="A030000";) from input file: /lus/scratch/fisherh/METplus_Data/met_test/data/sample_fcst/2005080700/wrfprs_ruc13_06.tm00_G212
DEBUG 1: [4] Reading input file: /lus/scratch/fisherh/METplus_Data/met_test/data/sample_fcst/2005080700/wrfprs_ruc13_03.tm00_G212
DEBUG 1: Reading data (name="APCP"; level="A030000";) from input file: /lus/scratch/fisherh/METplus_Data/met_test/data/sample_fcst/2005080700/wrfprs_ruc13_03.tm00_G212
DEBUG 1: Creating output file: sample_fcst_12L_2005080712V_12A.nc
DEBUG 2: Writing output variable "APCP_12" for the "sum" of "APCP/A030000".
DEBUG 1: Closing output file: sample_fcst_12L_2005080712V_12A.nc
```


Command: 

```
pcp_combine \
-sum 00000000_000000 1 20050807_120000 12 \
sample_obs_12L_2005080712V_12A.nc \
-pcpdir ${METPLUS_DATA}/met_test/data/sample_obs/ST2ml
```

**OUTPUT:** You should see the following:

```
..
/lus/scratch/fisherh/METplus_Data/met_test/data/sample_obs/ST2ml/ST2ml2005080703.Grb_G212
DEBUG 1: Reading data (name="APCP"; level="A010000";) from input file: /lus/scratch/fisherh/METplus_Data/met_test/data/sample_obs/ST2ml/ST2ml2005080703.Grb_G212
DEBUG 1: [11] Reading input file: /lus/scratch/fisherh/METplus_Data/met_test/data/sample_obs/ST2ml/ST2ml2005080702.Grb_G212
DEBUG 1: Reading data (name="APCP"; level="A010000";) from input file: /lus/scratch/fisherh/METplus_Data/met_test/data/sample_obs/ST2ml/ST2ml2005080702.Grb_G212
DEBUG 1: [12] Reading input file: /lus/scratch/fisherh/METplus_Data/met_test/data/sample_obs/ST2ml/ST2ml2005080701.Grb_G212
DEBUG 1: Reading data (name="APCP"; level="A010000";) from input file: /lus/scratch/fisherh/METplus_Data/met_test/data/sample_obs/ST2ml/ST2ml2005080701.Grb_G212
DEBUG 1: Creating output file: sample_obs_12L_2005080712V_12A.nc
DEBUG 2: Writing output variable "APCP_12" for the "sum" of "APCP/A010000".
DEBUG 1: Closing output file: sample_obs_12L_2005080712V_12A.nc

```

When PCP-Combine is finished, you may view the output NetCDF files it wrote using the ncdump and ncview utilities. Run the following commands to view contents of the NetCDF files:

```
ncview sample_fcst_12L_2005080712V_12A.nc &
ncview sample_obs_12L_2005080712V_12A.nc &
ncdump -h sample_fcst_12L_2005080712V_12A.nc
ncdump -h sample_obs_12L_2005080712V_12A.nc
```

Note, if ncview is not found when you run it on your system, you may need to load it first.  For example, on hera, you can use this command:

```
 module load ncview
```

The Plot-Data-Plane tool can be run to visualize any gridded data that the MET tools can read. It is a very helpful utility for making sure that MET can read data from your file, orient it correctly, and plot it at the correct spot on the earth. When using new gridded data in MET, it's a great idea to run it through Plot-Data-Plane first:

```
plot_data_plane \
sample_fcst_12L_2005080712V_12A.nc \
sample_fcst_12L_2005080712V_12A.ps \
'name="APCP_12"; level="(*,*)";'
```

We have run examples of the PCP-Combine -sum command, but the tool also supports the -add, -subtract, and -derive commands. While the -sum command defines a directory to be searched, for -add, -subtract, and -derive we tell PCP-Combine exactly which files to read and what data to process. The following command adds together 3-hourly precipitation from 4 forecast files, just like we did in the previous step with the -sum command:

```
pcp_combine -add \
${METPLUS_DATA}/met_test/data/sample_fcst/2005080700/wrfprs_ruc13_03.tm00_G212 03 \
${METPLUS_DATA}/met_test/data/sample_fcst/2005080700/wrfprs_ruc13_06.tm00_G212 03 \
${METPLUS_DATA}/met_test/data/sample_fcst/2005080700/wrfprs_ruc13_09.tm00_G212 03 \
${METPLUS_DATA}/met_test/data/sample_fcst/2005080700/wrfprs_ruc13_12.tm00_G212 03 \
add_APCP_12.nc
```

By default, PCP-Combine looks for accumulated precipitation, and the 03 tells it to look for 3-hourly accumulations. However, that 03 string can be replaced with a configuration string describing the data to be processed, which doesn't have to be accumulated precipation. The configuration string should be enclosed in single quotes. Below, we add together the U and V components of 10-meter wind from the same input file. You would not typically want to do this, but this demonstrates the functionality. We also use the -name command line option to define a descriptive output NetCDF variable name:

```
pcp_combine -add \
${METPLUS_DATA}/met_test/data/sample_fcst/2005080700/wrfprs_ruc13_03.tm00_G212 'name="UGRD"; level="Z10";' \
${METPLUS_DATA}/met_test/data/sample_fcst/2005080700/wrfprs_ruc13_03.tm00_G212 'name="VGRD"; level="Z10";' \
add_WINDS.nc \
-name UGRD_PLUS_VGRD
```

While the -add command can be run on one or more input files, the -subtract command requires exactly two. Let's rerun the wind example from above but do a subtraction instead:

```
pcp_combine -subtract \
${METPLUS_DATA}/met_test/data/sample_fcst/2005080700/wrfprs_ruc13_03.tm00_G212 'name="UGRD"; level="Z10";' \
${METPLUS_DATA}/met_test/data/sample_fcst/2005080700/wrfprs_ruc13_03.tm00_G212 'name="VGRD"; level="Z10";' \
subtract_WINDS.nc \
-name UGRD_MINUS_VGRD
```

Now run Plot-Data-Plane to visualize this output. Use the -plot_range option to specify a the desired plotting range, the -title option to add a title, and the -color_table option to switch from the default color table to one that's good for positive and negative values:

```
plot_data_plane \
subtract_WINDS.nc \
subtract_WINDS.ps \
'name="UGRD_MINUS_VGRD"; level="(*,*)";' \
-plot_range -15 15 \
-title "10-meter UGRD minus VGRD" \
-color_table ${MET_BUILD_BASE}/share/met/colortables/NCL_colortables/posneg_2.ctable
```

Run the following command to derive several summary metrics for both the 10-meter U and V wind components:

```
pcp_combine -derive min,max,mean,stdev \
${METPLUS_DATA}/met_test/data/sample_fcst/2005080700/wrfprs_ruc13_*.tm00_G212 \
-field 'name="UGRD"; level="Z10";' \
-field 'name="VGRD"; level="Z10";' \
derive_min_max_mean_stdev_WINDS.nc
```

In the above example, we used a wildcard to list multiple input file names.  And we used the -field command line option twice to specify two input fields.  For each input field, PCP-Combine loops over the input files, derives the requested metrics, and writes them to the output NetCDF file.  Run ncview to visualize this output:

```
ncview derive_min_max_mean_stdev_WINDS.nc &
```

# Gen-Vx-Mask

The Gen-Vx-Mask tool may be run to speed up the execution time of the other MET tools. Gen-Vx-Mask defines a bitmap masking region for your domain. It takes as input a gridded data file defining your domain and a second argument to define the area of interest (varies by masking type). It writes out a NetCDF file containing a bitmap for that masking region. You can run Gen-Vx-Mask iteratively, passing its output back in as input, to define more complex masking regions.

You can then use the output of Gen-Vx-Mask to define masking regions in the MET statistics tools. While those tools can read ASCII lat/lon polyline files directly, they are able to process the output of Gen-Vx-Mask much more quickly than the original polyline. The idea is to define your masking region once for your domain with Gen-Vx-Mask and apply the output many times in the MET statistics tools.

View the usage statement for Gen-Vx-Mask by simply typing the following:

```
gen_vx_mask
```

**OUTPUT:** You should see the following:

```
*** Model Evaluation Tools (METV10.0.0) ***

Usage: gen_vx_mask
        input_grid
        mask_file
        out_file
        [-type string]
        [-input_field string]
        [-mask_field string]
        [-complement]
        [-union | -intersection | -symdiff]
        [-thresh string]
        [-height n]
        [-width n]
        [-shapeno n]
        [-value n]
        [-name string]
        [-log file]
        [-v level]
        [-compress level]

        where   "input_grid" is a named grid, the path to a gridded data file, or an explicit grid specification string (required).
                   If set to a gen_vx_mask output file, automatically read mask data as the "input_field".
                "mask_file" defines the masking information (required).
                   For "poly", "box", "circle", and "track" masking, specify an ASCII Lat/Lon file.
                   For "grid" masking, specify a named grid, the path to a gridded data file, or an explicit grid specification.
                   For "data" masking specify a gridded data file.
                   For "solar_alt" and "solar_azi" masking, specify a gridded data file or a timestring in YYYYMMDD[_HH[MMSS]] format.
                   For "lat" and "lon" masking, no "mask_file" needed, simply repeat "input_grid".
                   For "shape" masking, specify a shapefile (suffix ".shp").
                "out_file" is the output NetCDF mask file to be written (required).
                "-type string" overrides the default masking type (poly) (optional)
                   "poly", "box", "circle", "track", "grid", "data", "solar_alt", "solar_azi", "lat", "lon" or "shape"
                "-input_field string" reads existing mask data from the "input_grid" gridded data file (optional).
                "-mask_field string" (optional).
                   For "data" masking, define the field from "mask_file" to be used.
                "-complement" computes the complement of the current mask (optional).
                "-union | -intersection | -symdiff" specify how to combine the "input_field" data with the current mask (optional).
                "-thresh string" defines the threshold to be applied (optional).
                   For "circle" and "track" masking, threshold the distance (km).
                   For "data" masking, threshold the values of "mask_field".
                   For "solar_alt" and "solar_azi" masking, threshold the computed solar values.
                   For "lat" and "lon" masking, threshold the latitude and longitude values.
                "-height n" and "-width n" (optional).
                   For "box" masking, specify these dimensions in grid units.
                "-shapeno n" (optional).
                   For "shape" masking, specify the shape number (0-based) to be used.
                "-value n" overrides the default output mask data value (1) (optional).
                "-name string" specifies the output variable name for the mask (optional).
                "-log file" outputs log messages to the specified file (optional).
                "-v level" overrides the default level of logging (2) (optional).
                "-compress level" overrides the compression level of NetCDF variable (0) (optional).

```

Start by making an output directory for Gen-Vx-Mask and changing directories:

```
mkdir -p ${METPLUS_TUTORIAL_DIR}/output/met_output/gen_vx_mask
cd ${METPLUS_TUTORIAL_DIR}/output/met_output/gen_vx_mask
```

Since Gen-Vx-Mask performs a simple masking step, no configuration file is needed.

We'll run the Gen-Vx-Mask tool to apply a polyline for the CONUS (Contiguous United States) to our model domain. Run Gen-Vx-Mask on the command line using the following command:

```
gen_vx_mask \
${METPLUS_DATA}/met_test/data/sample_obs/ST2ml/ST2ml2005080712.Grb_G212 \
${MET_BUILD_BASE}/share/met/poly/CONUS.poly \
CONUS_mask.nc \
-type poly -v 2
```

Re-run using verbosity level 3 and look closely at the log messages. How many grid points were included in this mask?

Gen-Vx-Mask should run very quickly since the grid is coarse (185x129 points) and there are 244 lat/lon points in the CONUS polyline. The more you increase the grid resolution and number of polyline points, the longer it will take to run. View the NetCDF bitmap file generated by executing the following command:

```
ncview CONUS_mask.nc &
```

Using a pre-defined NCEP grid from the NCEP ON388 Grid Identification Table, we'll create a latitude band, using the "lat" masking type, for the tropics region. Run Gen-Vx-Mask on the command line using the following command:

```
gen_vx_mask \
G004 \
G004 \
${METPLUS_TUTORIAL_DIR}/output/met_output/gen_vx_mask/G004_Tropics.nc \
-type lat -thresh 'ge-30 && le30'
```

Most of the grids defined in ON388 Table B can be referenced in MET as "GNNN" where NNN is the 3-digit grid number. Run "ncdump -h" on the output file and notice that the mask variable is named "lat_mask":

```
ncdump -h ${METPLUS_TUTORIAL_DIR}/output/met_output/gen_vx_mask/G004_Tropics.nc
```

**OUTPUT:** You should see the following:

```
float lat_mask(lat, lon) ;
        lat_mask:long_name = "lat_mask masking region" ;
        lat_mask:_FillValue = -9999.f ;
        lat_mask:mask_type = "lat>=-30&&<=30" ;
```

Use the "-name" command line option, as shown below, to override this default.

To compute the intersection or union of two masks, use the output from the first run as input to the second. Run Gen-Vx-Mask on the command line using the following command, which uses the "lon" masking type:

```
gen_vx_mask \
${METPLUS_TUTORIAL_DIR}/output/met_output/gen_vx_mask/G004_Tropics.nc \
${METPLUS_TUTORIAL_DIR}/output/met_output/gen_vx_mask/G004_Tropics.nc \
${METPLUS_TUTORIAL_DIR}/output/met_output/gen_vx_mask/G004_EastPac.nc \
-type lon -thresh 'le-70 && ge-130' -intersection -name EastPac
```

Compare this intersection output to the union of the two masks, computed below:

```
gen_vx_mask \
${METPLUS_TUTORIAL_DIR}/output/met_output/gen_vx_mask/G004_Tropics.nc \ ${METPLUS_TUTORIAL_DIR}/output/met_output/gen_vx_mask/G004_Tropics.nc \
${METPLUS_TUTORIAL_DIR}/output/met_output/gen_vx_mask/G004_EastPac.nc \
-type lon -thresh 'le-70 && ge-130' -union
```

Now we'll use the "grid" masking type to select a subgrid from a larger grid. Run Gen-Vx-Mask on the command line using the following command:

```
gen_vx_mask \
G004 \
${METPLUS_DATA}/met_test/data/sample_obs/ST2ml/ST2ml2005080712.Grb_G212 \
${METPLUS_TUTORIAL_DIR}/output/met_output/gen_vx_mask/G004_SUBGRID.nc \
-type grid
```

we provide examples for land/sea mask and also a solar altitude to show where it is daytime on a global grid.

Run Gen-Vx-Mask on the command line using the following command:

```
gen_vx_mask \
${METPLUS_DATA}/model_applications/medium_range/grid_to_obs/gfs/pgbf00.gfs.2017060100 \
${METPLUS_DATA}/model_applications/medium_range/grid_to_obs/gfs/pgbf00.gfs.2017060100 \
${METPLUS_TUTORIAL_DIR}/output/met_output/gen_vx_mask/GFS_LAND.nc \
-type data -mask_field 'name="LAND"; level="L0";' -thresh eq1 -name LAND
```

A corresponding water mask could be created using two different methods. One way is to simply rerun the land mask command above using the -complement option:

```
gen_vx_mask \
${METPLUS_DATA}/model_applications/medium_range/grid_to_obs/gfs/pgbf00.gfs.2017060100 \
${METPLUS_DATA}/model_applications/medium_range/grid_to_obs/gfs/pgbf00.gfs.2017060100 \
${METPLUS_TUTORIAL_DIR}/output/met_output/gen_vx_mask/GFS_LAND_COMP.nc \
-type data -mask_field 'name="LAND"; level="L0";' -thresh eq1 -name LAND_COMP -complement
```

Another way is to specify a different threshold (eq1 instead of eq0) rather than taking the complement:

```
gen_vx_mask \
${METPLUS_DATA}/model_applications/medium_range/grid_to_obs/gfs/pgbf00.gfs.2017060100 \
${METPLUS_DATA}/model_applications/medium_range/grid_to_obs/gfs/pgbf00.gfs.2017060100 \
${METPLUS_TUTORIAL_DIR}/output/met_output/gen_vx_mask/GFS_WATER.nc \
-type data -mask_field 'name="LAND"; level="L0";' -thresh eq0 -name WATER
```

Now we'll run Gen-Vx-Mask to show where it’s daytime on a global grid:

```
gen_vx_mask \
G004 \
20170601_183000 \
${METPLUS_TUTORIAL_DIR}/output/met_output/gen_vx_mask/SOLAR_DAY.nc \
-type solar_alt -thresh ge0 -name DAY
```

Next, combine the LAND output from the previous run with the solar altitude mask for daytime:

```
gen_vx_mask \
${METPLUS_TUTORIAL_DIR}/output/met_output/gen_vx_mask/GFS_LAND.nc \
20170601_183000 \
${METPLUS_TUTORIAL_DIR}/output/met_output/gen_vx_mask/DAYLIGHT_LAND.nc \
-type solar_alt -thresh ge0 -name DAYLIGHT_LAND -intersection
```

This creates a mask for grid points on land experiencing daylight at 18:30 UTC on 20170601.

We provide examples for using the "track" masking type using BEST track hurricane data and "circle" masking type.

Start by extracting the lat/lon locations for Hurricane Dorian:

```
echo "DORIAN" > ${METPLUS_TUTORIAL_DIR}/output/met_output/gen_vx_mask/dorian.poly
```

```
cat ${METPLUS_DATA}/model_applications/medium_range/dorian_data/track_data/bal052019.dat | awk '{printf "%d %d\n", $7, $8}' | awk '{printf "%.1f %.1f\n", $1/(10), $2/(-10)}' | uniq >> ${METPLUS_TUTORIAL_DIR}/output/met_output/gen_vx_mask/dorian.poly
```

Inspect the dorian.poly file that begins with "DORIAN" and has the lat/lon storm locations on subsequent lines.

```
cat ${METPLUS_TUTORIAL_DIR}/output/met_output/gen_vx_mask/dorian.poly
```

Compute a mask for all grid points within 200 km of the Hurricane Dorian track. Run Gen-Vx-Mask using the following command:

```
gen_vx_mask \
G003 \
${METPLUS_TUTORIAL_DIR}/output/met_output/gen_vx_mask/dorian.poly \
${METPLUS_TUTORIAL_DIR}/output/met_output/gen_vx_mask/Dorian_Track.nc \
-type track -name Dorain_Track -thresh le200
```

Extract the first track point for Dorian and use the circle masking option to select all grid points within 500 km:

```
head -2 ${METPLUS_TUTORIAL_DIR}/output/met_output/gen_vx_mask/dorian.poly > ${METPLUS_TUTORIAL_DIR}/output/met_output/gen_vx_mask/dorian_first.poly
```

Run Gen-Vx-Mask on the command line using the following command:

```
gen_vx_mask \
G003 \
${METPLUS_TUTORIAL_DIR}/output/met_output/gen_vx_mask/dorian_first.poly \
${METPLUS_TUTORIAL_DIR}/output/met_output/gen_vx_mask/Dorian_Origin.nc \
-type circle -name Dorain_Track -thresh le500
```

The "circle" mask type draws a circle around each of the lat/lon points in the input poly file. The "circle" option may be useful when verifying within a certain radius of known radar locations. If you rerun without the "-thresh" command line option, Gen-Vx-Mask still runs but prints a warning message:

```
WARNING: apply_circle_mask() -> since "-thresh" was not used to specify a threshold in kilometers for circle masking, the minimum distance to the points will be written.
```

We will demonstrate the Gen-Vx-Mask "shape" masking type using freely available shapefiles from Natural Earth.  While multiple resolutions are provided, we'll use the coarsest version for this example since it's the smallest in size.

Download the Natural Earth administrative shapefiles for countries boundaries.

```
cd ${METPLUS_TUTORIAL_DIR}/output/met_output/gen_vx_mask
mkdir ne_shapefiles; cd ne_shapefiles
wget https://www.naturalearthdata.com/http//www.naturalearthdata.com/download/110m/cultural/ne_110m_admin_0_countries.zip
unzip ne_110m_admin_0_countries.zip
```

Run the gis_dump_dbf to dump the contents of the database file. Let's figure out which record corresponds to India.

```
gis_dump_dbf ne_110m_admin_0_countries.dbf | egrep "Record |USA|Canada|Mexico"
```

Looks like the record Canada has index 3, USA has index 4, and Mexico has index 27.

Run gen_vx_mask to define the mask for the USA.

```
gen_vx_mask G004 ne_110m_admin_0_countries.shp G004_USA_mask.nc -name USA -type shape -shapeno 4 -v 3
```

Re-run to compute the union with Canada.

```
gen_vx_mask G004_USA_mask.nc ne_110m_admin_0_countries.shp G004_USA_Canda_mask.nc -name USA_Canada -type shape -shapeno 3 -union -v 3
```

Re-run to add Mexico.

```
gen_vx_mask G004_USA_Canda_mask.nc ne_110m_admin_0_countries.shp G004_North_America_mask.nc -name North_America -type shape -shapeno 27 -union -v 3
```

The result is good but not perfect. There are a few missing grid points along the boundary. But this demonstrates how the tool works. Consider re-running all three commands again, but this time use the "-value" command line option to define the mask value to be written. Just make "-value" match the "-shapeno" option (.e.g. -value 4 for USA, -value 3 for Canada, and -value 27, for Mexico). 

# Grid-Stat 
The Grid-Stat tool provides verification statistics for a matched forecast and observation grid. If the forecast and observation grids do not match, the regrid section of the configuration file controls how the data can be interpolated to a common grid. All of the forecast gridpoints in each spatial verification region of interest are matched to observation gridpoints. The matched gridpoints within each verification region are used to compute the verification statistics.

The output statistics generated by Grid-Stat include continuous partial sums and statistics, vector partial sums and statistics, categorical tables and statistics, probabilistic tables and statistics, neighborhood statistics, and gradient statistics. The computation and output of these various statistics types is controlled by the output_flag in the configuration file.

View the usage statement for Grid-Stat by simply typing the following:

```
grid_stat
```

**OUTPUT:** You should see the following:

```
*** Model Evaluation Tools (METV10.0.0) ***

Usage: grid_stat
        fcst_file
        obs_file
        config_file
        [-outdir path]
        [-log file]
        [-v level]
        [-compress level]

        where   "fcst_file" is a gridded forecast file containing the field(s) to be verified (required).
                "obs_file" is a gridded observation file containing the verifying field(s) (required).
                "config_file" is a GridStatConfig file containing the desired configuration settings (required).
                "-outdir path" overrides the default output directory (.) (optional).
                "-log file" outputs log messages to the specified file (optional).
                "-v level" overrides the default level of logging (2) (optional).
                "-compress level" overrides the compression level of NetCDF variable (0) (optional).

```

Start by making an output directory for Grid-Stat and changing directories:

```
mkdir -p ${METPLUS_TUTORIAL_DIR}/output/met_output/grid_stat
cd ${METPLUS_TUTORIAL_DIR}/output/met_output/grid_stat
```

The behavior of Grid-Stat is controlled by the contents of the configuration file passed to it on the command line. The default Grid-Stat configuration file may be found in the data/config/GridStatConfig_default file. Prior to modifying the configuration file, users are advised to make a copy of the default:

```
cp ${MET_BUILD_BASE}/share/met/config/GridStatConfig_default GridStatConfig_tutorial
```

Open up the GridStatConfig_tutorial file for editing with your preferred text editor.

```
vi GridStatConfig_tutorial
```

The configurable items for Grid-Stat are used to specify how the verification is to be performed. The configurable items include specifications for the following:

The forecast fields to be verified at the specified vertical level or accumulation interval
The threshold values to be applied
The areas over which to aggregate statistics - as predefined grids, configurable lat/lon polylines, or gridded data fields
The confidence interval methods to be used
The smoothing methods to be applied (as opposed to interpolation methods)
The types of verification methods to be used
You may find a complete description of the configurable items in the grid_stat configuration file section of the MET User's Guide. Please take some time to review them.

For this tutorial, we'll configure Grid-Stat to verify the 12-hour accumulated precipitation output of PCP-Combine. We'll be using Grid-Stat to verify a single field using NetCDF input for both the forecast and observation files. However, Grid-Stat may in general be used to verify an arbitrary number of fields. Edit the GridStatConfig_tutorial file as follows:

* Set:

```
fcst = {
   field = [
      {
        name       = "APCP_12";
        level      = [ "(*,*)" ];
        cat_thresh = [ >0.0, >=5.0, >=10.0 ];
      }
   ];
}
obs = fcst;
```
To verify the field of precipitation accumulated over 12 hours using the 3 thresholds specified.

```
mask = {
   grid = [];
   poly = [ "../gen_vx_mask/CONUS_mask.nc",
            "MET_BASE/poly/NWC.poly",
            "MET_BASE/poly/SWC.poly",
            "MET_BASE/poly/GRB.poly",
            "MET_BASE/poly/SWD.poly",
            "MET_BASE/poly/NMT.poly",
            "MET_BASE/poly/SMT.poly",
            "MET_BASE/poly/NPL.poly",
            "MET_BASE/poly/SPL.poly",
            "MET_BASE/poly/MDW.poly",
            "MET_BASE/poly/LMV.poly",
            "MET_BASE/poly/GMC.poly",
            "MET_BASE/poly/APL.poly",
            "MET_BASE/poly/NEC.poly",
            "MET_BASE/poly/SEC.poly" ];
}
```
* In the boot dictionary, set:

```
n_rep = 500;

```
To turn on the computation of bootstrap confidence intervals using 500 replicates.

* In the nbrhd dictionary, set:

```
width          = [ 3, 5 ];
cov_thresh = [ >=0.5, >=0.75 ];
```
To define two neighborhood sizes and two fractional coverage field thresholds.

* Set:
```
output_flag = {
   fho     = NONE;
   ctc      = BOTH;
   cts      = BOTH;
   mctc   = NONE;
   mcts   = NONE;
   cnt     = BOTH;
   sl1l2   = BOTH;
   sal1l2 = NONE;
   vl1l2   = NONE;
   val1l2 = NONE;
   pct     = NONE;
   pstd   = NONE;
   pjc     = NONE;
   prc     = NONE;
   eclv    = NONE;
   nbrctc = BOTH;
   nbrcts = BOTH;
   nbrcnt = BOTH;
   grad    = BOTH;
   dmap  = NONE;
}
```

To compute contingency table counts (CTC), contingency table statistics (CTS), continuous statistics (CNT), scalar partial sums (SL1L2), neighborhood contingency table counts (NBRCTC), neighborhood contingency table statistics (NBRCTS), and neighborhood continuous statistics (NBRCNT).

Next, run Grid-Stat on the command line using the following command:

```
grid_stat \
${METPLUS_TUTORIAL_DIR}/output/met_output/pcp_combine/sample_fcst_12L_2005080712V_12A.nc \
${METPLUS_TUTORIAL_DIR}/output/met_output/pcp_combine/sample_obs_12L_2005080712V_12A.nc \
${METPLUS_TUTORIAL_DIR}/output/met_output/grid_stat/GridStatConfig_tutorial \
-outdir ${METPLUS_TUTORIAL_DIR}/output/met_output/grid_stat \
-v 2
```

Grid-Stat is now performing the verification tasks we requested in the configuration file. It should take a minute or two to run. The status messages written to the screen indicate progress.

In this example, Grid-Stat performs several verification tasks in evaluating the 12-hour accumulated precipiation field:

* For continuous statistics and partial sums (CNT and SL1L2), 15 output lines each: (1 field * 15 masking regions)
* For contingency table counts and statistics (CTC and CTS), 45 output lines each: (1 field * 3 raw thresholds * 15 masking regions)
* For neighborhood methods (NBRCNT, NBRCTC, and NBRCTS), 90 output lines each: (1 field * 3 raw thresholds * 2 neighborhood sizes * 15 masking regions)

To greatly increase the runtime performance of Grid-Stat, you could disable the computation of bootstrap confidence intervals in the configuration file. Edit the GridStatConfig_tutorial file as follows:

```
vi GridStatConfig_tutorial
```

* In the boot dictionary, set:

```
n_rep = 0;
```
To disable the computation of bootstrap confidence intervals.

Now, try rerunning the Grid-Stat command listed above and notice how much faster it runs. While bootstrap confidence intervals are nice to have, they take a long time to compute, especially for gridded data.

The output of Grid-Stat is one or more ASCII files containing statistics summarizing the verification performed and a NetCDF file containing difference fields. In this example, the output is written to the current directory, as we requested on the command line. It should now contain 10 Grid-Stat output files beginning with the grid_stat_ prefix, one each for the CTC, CTS, CNT, SL1L2, GRAD, NBRCTC, NBRCTS, and NBRCNT ASCII files, a STAT file, and a NetCDF matched pairs file.

The format of the CTC, CTS, CNT, and SL1L2 ASCII files will be covered for the Point-Stat tool. The neighborhood method and gradient output are unique to the Grid-Stat tool.

* Rather than comparing forecast/observation values at individual grid points, the neighborhood method compares areas of forecast values to areas of observation values. At each grid box, a fractional coverage value is computed for each field as the number of grid points within the neighborhood (centered on the current grid point) that exceed the specified raw threshold value. The forecast/observation fractional coverage values are then compared rather than the raw values themselves.
* Gradient statistics are computed on the forecast and observation gradients in the X and Y directions.

Execute the following command to view the NetCDF output of Grid-Stat:

```
ncview grid_stat_120000L_20050807_120000V_pairs.nc &
```
Click through the 2d vars variable names in the ncview window to see plots of the forecast, observation, and difference fields for each masking region. If you see a warning message about the min/max values being zero, just click OK.

Now dump the NetCDF header:

```
ncdump -h grid_stat_120000L_20050807_120000V_pairs.nc
```
View the NetCDF header to see how the variable names are defined.

Change to the ${METPLUS_TUTORIAL_DIR}

```
cd ${METPLUS_TUTORIAL_DIR}
```

Review the use case configuration file: GridStat.conf
Open the file and look at all of the configuration variables that are defined. This use-case shows a simple example of running Grid-Stat on 3-hour accumulated precipitation forecasts from WRF to Stage II quantitative precipitation estimates.

```
less ${METPLUS_BUILD_BASE}/parm/use_cases/met_tool_wrapper/GridStat/GridStat.conf
```

Note: Forecast and observation variables are referred to individually including reference to both the NAMES and LEVELS, which relate to.

```
FCST_VAR1_NAME = APCP
FCST_VAR1_LEVELS = A03
OBS_VAR1_NAME = APCP_03
OBS_VAR1_LEVELS = "(*,*)"
```

Which relates to the following fields in the MET configuration file

```
fcst = {
  field = [
    {
     name = "APCP";
     level = [ "A03" ];
    }
  ];
}
obs = {
  field = [
    {
     name = "APCP_03";
     level = [ "(*,*)" ];
    }
  ];
}
```

Also note: Paths in GridStat.conf may reference other config options defined in a different configuration files. For example:

```
FCST_GRID_STAT_INPUT_DIR = {INPUT_BASE}/met_test/data/sample_fcst
```
where **INPUT_BASE** which is set in the tutorial.conf configuration file. METplus config variables can reference other config variables even if they are defined in a config file that is read afterwards.

Run the use case:

```
run_metplus.py \
${METPLUS_BUILD_BASE}/parm/use_cases/met_tool_wrapper/GridStat/GridStat.conf \
${METPLUS_TUTORIAL_DIR}/tutorial.conf \
config.OUTPUT_BASE=${METPLUS_TUTORIAL_DIR}/output/GridStat
```
METplus is finished running when control returns to your terminal console and you see the following text:
```
INFO: METplus has successfully finished running.
```

Review the output files:
You should have output files in the following directories:

```
ls ${METPLUS_TUTORIAL_DIR}/output/GridStat/met_tool_wrapper/GridStat/GridStat/2005080700
```
**OUTPUT:** You should see the following:
```
* grid_stat_WRF_APCP_vs_MC_PCP_APCP_03_120000L_20050807_120000V_eclv.txt
* grid_stat_WRF_APCP_vs_MC_PCP_APCP_03_120000L_20050807_120000V.stat
* grid_stat_WRF_APCP_vs_MC_PCP_APCP_03_120000L_20050807_120000V_grad.txt
```

Take a look at some of the files to see what was generated.  Beyond the .stat file, the Economic Cost/Loss Value (eclv) and Gradient (grad) line types were also written to separate .txt files.  If you inspect ${METPLUS_BUILD_BASE}/parm/met_config/GridStatConfig_wrapped, you will notice that the ctc and cts line type settings are "STAT" while eclv and grad line types are set to "BOTH".

```
less ${METPLUS_TUTORIAL_DIR}/output/GridStat/met_tool_wrapper/GridStat/GridStat/2005080700/grid_stat_WRF_APCP_vs_MC_PCP_APCP_03_120000L_20050807_120000V.stat
```

Review the log output:
Log files for this run are found in ${METPLUS_TUTORIAL_DIR}/output/GridStat/logs. The filename contains a timestamp of the current day.

```
ls -1 ${METPLUS_TUTORIAL_DIR}/output/GridStat/logs/metplus.log.*
```

Review the Final Configuration File
The final configuration file is called metplus_final.conf. This contains all of the configuration variables used in the run. It is found in the top level of OUTPUT_BASE.

```
less ${METPLUS_TUTORIAL_DIR}/output/GridStat/metplus_final.conf
```

# ASCII2NC Tool
The ASCII2NC tool reformats ASCII point observations into the intermediate NetCDF format that Point-Stat and Ensemble-Stat read. ASCII2NC simply reformats the data and does much less filtering of the observations than PB2NC does. ASCII2NC supports a simple 11-column format, described below, the Little-R format often used in data assimilation, SURFace RADiation (SURFRAD) data, Western Wind and Solar Integration Studay (WWSIS) data, and AErosol RObotic NEtwork (Aeronet) data versions 2 and 3 format. MET version 9.0 added support for passing observations to ASCII2NC using a Python script.  Future version of MET may be enhanced to support additional commonly used ASCII point observation formats based on community input.

**MET POINT OBSERVATION FORMAT**
The MET point observation format consists of one observation value per line. Each input observation line should consist of the following 11 columns of data:
1. **Message_Type**
1. **Station_ID**
1. **Valid_Time** in YYYYMMDD_HHMMSS format
1. **Lat** in degrees North
1. **Lon** in degrees East
1. **Elevation** in meters above sea level
1. **Variable_Name** for this observation (or GRIB_Code for backward compatibility)
1. **Level** as the pressure level in hPa or accumulation interval in hours
1. **Height** in meters above sea level or above ground level
1. **QC_String** quality control string
1. **Observation_Value**

It is the user's responsibility to get their ASCII point observations into this format.
View the usage statement for ASCII2NC by simply typing the following:

```
ascii2nc
```

**OUTPUT:** You should see the following:

```
Usage: ascii2nc
        ascii_file1 [ascii_file2 ... ascii_filen]
        netcdf_file
        [-format ASCII_format]
        [-config file]
        [-mask_grid string]
        [-mask_poly file]
        [-mask_sid file|list]
        [-log file]
        [-v level]
        [-compress level]

        where   "ascii_file" is the formatted ASCII observation file to be converted to NetCDF format (required).
                "netcdf_file" indicates the name of the output NetCDF file to be written (required).
                "-format ASCII_format" may be set to "met_point", "little_r", "surfrad", "wwsis", "aeronet", "aeronetv2", "aeronetv3", "python" (optional).
                "-config file" uses the specified configuration file to generate summaries of the fields in the ASCII files (optional).
                "-mask_grid string" is a named grid or a data file defining the grid for filtering the point observations spatially (optional).
                "-mask_poly file" is a polyline file, the output of gen_vx_mask, or a gridded data file with field information for filtering the point observations spatially (optional).
                "-mask_sid file|list" is a station ID masking file or a comma-separated list of station ID's for filtering the point observations spatially (optional).
                   For a list of length greater than one, the first element is stored as the mask name (optional).
                "-log file" outputs log messages to the specified file (optional).
                "-v level" overrides the default level of logging (2) (optional).
                "-compress level" overrides the compression level of NetCDF variable (0) (optional).

        The "met_point" ASCII format consists of 11 columns:
                Message_Type Station_ID Valid_Time(YYYYMMDD_HHMMSS)
                Lat(Deg North) Lon(Deg East) Elevation(msl)
                Var_Name(or GRIB_Code) Level Height(msl or agl)
                QC_String Observation_Value

                where   "Level" is the pressure level (hPa) or accumulation interval (HH[MMSS]).
                        "Height" is meters above sea level or above ground level for the observation (msl or agl).

                        Use a value of "-9999" or "NA" to indicate missing data.
```

Start by making an output directory for ASCII2NC and changing directories:

```
mkdir -p ${METPLUS_TUTORIAL_DIR}/output/met_output/ascii2nc
cd ${METPLUS_TUTORIAL_DIR}/output/met_output/ascii2nc
```

Since ASCII2NC performs a simple reformatting step, typically no configuration file is needed. However, when processing high-frequency (1 or 3-minute) SURFRAD data, a configuration file may be used to define a time window and summary metric for each station. For example, you might compute the average observation value +/- 15 minutes at the top of each hour for each station. In this example, we will not use a configuration file.

The sample ASCII observations in the MET tarball are still identified by GRIB code rather than the newer variable name option.

Dump that file and notice that the GRIB codes in the seventh column could be replaced by corresponding variable names.

For example, 52 corresponds to RH:

```
cat ${METPLUS_DATA}/met_test/data/sample_obs/ascii/sample_ascii_obs.txt
```

Run ASCII2NC on the command line using the following command:

```
ascii2nc \
${METPLUS_DATA}/met_test/data/sample_obs/ascii/sample_ascii_obs.txt \
tutorial_ascii.nc \
-v 2
```

ASCII2NC should perform this reformatting step very quickly since the sample file only contains data for 5 stations.

When ASCII2NC is finished, you may view the output NetCDF file it wrote using the ncdump utility.
Run the following command to view the header of the NetCDF output file:

```
ncdump -h tutorial_ascii.nc

```

The NetCDF header should look nearly identical to the output of the NetCDF output of PB2NC. You can see the list of stations for which we have data by inspecting the hdr_sid_table variable:

```
ncdump -v hdr_sid_table tutorial_ascii.nc
```
Feel free to inspect the contents of the other variables as well.
This ASCII data only contains observations at a few locations.
Use the plot_point_obs to plot the locations, increasing the level of verbosity to 3 to see more detail:

```
plot_point_obs \
tutorial_ascii.nc \
tutorial_ascii.ps \
-data_file ${METPLUS_DATA}/met_test/data/sample_fcst/2007033000/nam.t00z.awip1236.tm00.20070330.grb \
-v 3
```

Next, we'll use the NetCDF output of PB2NC and ASCII2NC to perform Grid-to-Point verification using the Point-Stat tool.

# Point-Stat Tool
The Point-Stat tool provides verification statistics for comparing gridded forecasts to observation points, as opposed to gridded analyses like Grid-Stat. The Point-Stat tool matches gridded forecasts to point observation locations using one or more configurable interpolation methods. The tool then computes a configurable set of verification statistics for these matched pairs. Continuous statistics are computed over the raw matched pair values. Categorical statistics are generally calculated by applying a threshold to the forecast and observation values. Confidence intervals, which represent a measure of uncertainty, are computed for all of the verification statistics.

```
point_stat
```

**OUTPUT:** You should see the following:

```

*** Model Evaluation Tools (METV10.0.0) ***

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

```
