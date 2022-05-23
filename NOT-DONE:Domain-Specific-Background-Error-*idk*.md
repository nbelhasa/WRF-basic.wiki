# Prepare input files 
netCDF WRF forecast output ("wrfout")

# Running GEN_BE
The main script : WRFDA/var/scripts/gen_be/gen_be_wrapper.ksh

Choose working directory
```
mkdir /lus/scratch/$USER/wrf/BE
cd /lus/scratch/$USER/wrf/BE
cp /lus/ftp/gfs/wrf/wrfda/GEN_BE/gen_be_wrapper.ksh .
```

View the namelist used to produce the `wrfout` files

```
vi /lus/scratch/$USER/wrf/wrfbase/run/namelist.input
```


from **namelist.input**

| From namelist.input | Line Change in gen_be_wrapper.ksh | explanation | 
| ------------- | ------------- |------------- |
| start_day, start_hour , start_minute , start_second | export START_DATE=2021122900 | the first perturbation valid date |
| end_day, end_hour , end_minute , end_second | export START_DATE=2021122900 | the last perturbation valid date |
| e_vert = 57 | export NUM_LEVELS=56 | e_vert - 1 |


```
export WRFVAR_DIR=/lus/scratch/$USER/wrf/BE/
export NL_CV_OPTIONS=5 # 5 for CV5, 7 for CV7
export START_DATE=2021122900 # the first perturbation valid date
export END_DATE=2022010600 # the last perturbation valid date
export NUM_LEVELS=57 # e_vert - 1
export BIN_TYPE=5 # How data is binned for calculating statistics
export FC_DIR=/lus/scratch/$USER/wrf/wrfbase/run/ # where wrf forecasts are
export DOMAIN=02
```
********
/lus/work/yingz/WRFDA/
*********