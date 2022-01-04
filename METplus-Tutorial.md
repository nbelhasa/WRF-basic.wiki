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

`source METplus-4.0.0_TutorialSetup.sh`

`which run_metplus.py`

 /lus/sw/.local/METplus-4.0.0/ush/run_metplus.py


Run the 'point_stat' command without any arguments


`point_stat`

