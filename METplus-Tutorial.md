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
