# Create a working directory and set up analysis time at 2021071606

```
mkdir $WORK_DIR/2021071606
cd $WORK_DIR/2021071606
```
# Run WPS (ungird and metgrid) to produce met_em.d0*

Create a working directory

```
mkdir $WORK_DIR/2021071606/WRF_WPS
cd $WORK_DIR/2021071606/WRF_WPS
ln -sf /lus/ftp/gfs/wrf/wrfda/CASE/wps/geo_em.d0* .
cp -rf /lus/ftp/gfs/wrf/wrfda/CASE/wps/link_grib.csh .

```

Edit namelist and run ungrid

```
./link_grib.csh /lus/ftp/gfs/wrf/wrfda/CASE/DATA/gfs/fnl_20210717*
cp /lus/ftp/gfs/wrf/wrfda/CASE/namelist/namelist.wps namelist.wps
vi namelist.wps
```
Change the lines to: 

```
 start_date = '2021-07-17_00:00:00','2021-07-17_00:00:00','2021-07-17_00:00:00',
 end_date   = '2021-07-17_18:00:00','2021-07-17_18:00:00','2021-07-17_18:00:00',

```
continue to ungrib
```
ln -sf /lus/ftp/gfs/wrf/wrfda/CASE/wps/Variable_Tables/Vtable.GFS Vtable
ln -sf /lus/ftp/gfs/wrf/wrfda/CASE/executables/ungrib.exe .
./ungrib.exe
```

Run metgrid

```
cp -r /lus/ftp/gfs/wrf/wrfda/CASE/wps/metgrid metgrid
ln –sf /lus/ftp/gfs/wrf/wrfda/CASE/executables/metgrid.exe .
cp /lus/ftp/gfs/wrf/wrfda/CASE/pbs/metgrid.pbs .
qsub metgrid.pbs
```
# Run WRF REAL to produce wrfinput and wrfbdy

Create a working directory

```
mkdir $WORK_DIR/2021071606/WRF_REAL
cd $WORK_DIR/2021071606/WRF_REAL
ln -sf $WORK_DIR/2021071606/WRF_WPS/met_em.d0* .
cp /lus/ftp/gfs/wrf/wrfda/CASE/namelist/gribmap.txt .

```

Edit namelist 

```
cp /lus/ftp/gfs/wrf/wrfda/CASE/namelist/namelist.input_wrf namelist.input
vi namelist.input
```

Change the lines to: 

```
 start_year                          = 2021, 2021, 2021,
 start_month                         = 07, 07, 07,
 start_day                           = 17, 17, 17,
 start_hour                          = 00, 00, 00,
 start_minute                        = 00,   00,   00,
 start_second                        = 00,   00,   00,
 end_year                            = 2021, 2021, 2021,
 end_month                           = 07, 07, 07,
 end_day                             = 17, 17, 17,
 end_hour                            = 18, 18, 18,
 end_minute                          = 00,   00,   00,
 end_second                          = 00,   00,   00,
```

Run real: 

```
ln -sf /lus/ftp/gfs/wrf/wrfda/CASE/executables/real.exe .
cp /lus/ftp/gfs/wrf/wrfda/CASE/pbs/wrf2.pbs .
qsub wrf2.pbs 

```

# Run WRFDA 3dvar with conventional observation data

Create a working directory

```
mkdir $WORK_DIR/2021071606/WRF_3DVAR
cd $WORK_DIR/2021071606/WRF_3DVAR
```

Run OBSPROC

```
cp /lus/ftp/gfs/wrf/wrfda/CASE/namelist/namelist.obsproc namelist.obsproc
```

change the namelist 

```
&record2
 time_window_min  = '2021-07-16_22:30:00',
 time_analysis    = '2021-07-17_00:00:00',
 time_window_max  = '2021-07-17_01:30:00',
/

```

then:
```
cp /lus/ftp/gfs/wrf/wrfda/CASE/namelist/obserr.txt .
ln -sf /lus/ftp/gfs/wrf/wrfda/CASE/DATA/gts/obs.2021071700.clean ob.littler
ln -sf /lus/ftp/gfs/wrf/wrfda/CASE/executables/obsproc.exe .
./obsproc.exe >& obsproc.out
```

You will find: `obs_gts_2021-07-17_00:00:00.3DVAR` in the output

Run WRFDA 3DVAR for domain 1
```
cp /lus/ftp/gfs/wrf/wrfda/CASE/namelist/LANDUSE.TBL .
cp /lus/ftp/gfs/wrf/wrfda/CASE/namelist/namelist.input_d1 namelist.input
vi namelist.input
```

change the following: 
```
&wrfvar18
analysis_date="2021-07-17_00:00:00.0000",
......
&wrfvar21
time_window_min="2021-07-16_22:30:00.0000",
/
&wrfvar22
time_window_max="2021-07-17_01:30:00.0000",
/
/
&time_control
start_year=2021, 2021,
start_month=07, 07,
start_day=17, 17,
start_hour=00, 00,
end_year=2021, 2021,
end_month=07, 07,
end_day=17, 17,
end_hour=18, 18,
/

```

then

```
ln -sf /lus/ftp/gfs/wrf/wrfda/CASE/BE/be.dat_d1_7-9 be.dat
ln -sf obs_gts_2021-07-17_00:00:00.3DVAR ob.ascii
ln -sf $WORK_DIR/2021071606/WRF_REAL/wrfinput_d01 fg
ln -sf /lus/ftp/gfs/wrf/wrfda/CASE/executables/da_wrfvar.exe .
cp /lus/ftp/gfs/wrf/wrfda/CASE/pbs/3dvar.pbs .
qsub 3dvar.pbs
mv wrfvar_output wrfvar_output_d01
```

# Run WRFDA 3DVAR for domain 2

```
cp /lus/ftp/gfs/wrf/wrfda/CASE/namelist/namelist.input_d2 namelist.input
vi namelist.input
```

change the following: 
```
&wrfvar18
analysis_date="2021-07-17_00:00:00.0000",
......
&wrfvar21
time_window_min="2021-07-16_22:30:00.0000",
/
&wrfvar22
time_window_max="2021-07-17_01:30:00.0000",
/
&time_control
start_year=2021, 2021,
start_month=07, 07,
start_day=17, 17,
start_hour=00, 00,
end_year=2021, 2021,
end_month=07, 07,
end_day=17, 17,
end_hour=18, 18,
```

then: 

```
ln -sf /lus/ftp/gfs/wrf/wrfda/CASE/BE/be.dat_d2_7-9 be.dat
ln -sf $WORK_DIR/2021071606/WRF_REAL/wrfinput_d02 fg
qsub 3dvar.pbs
mv wrfvar_output wrfvar_output_d02

```

# Run WRFDA 3DVAR for domain 3

```
cp /lus/ftp/gfs/wrf/wrfda/CASE/namelist/namelist.input_d3 namelist.input
vi namelist.input

```

change the following: 

```
&wrfvar18
analysis_date="2021-07-17_00:00:00.0000",
......
&wrfvar21
time_window_min="2021-07-16_22:30:00.0000",
/
&wrfvar22
time_window_max="2021-07-17_01:30:00.0000",
/
&time_control
start_year=2021, 2021,
start_month=07, 07,
start_day=17, 17,
start_hour=00, 00,
end_year=2021, 2021,
end_month=07, 07,
end_day=17, 17,
end_hour=18, 18,
```

then: 

```
ln -sf /lus/ftp/gfs/wrf/wrfda/CASE/BE/be.dat_d3_7-9 be.dat
ln -sf $WORK_DIR/2021071606/WRF_REAL/wrfinput_d03 fg
qsub 3dvar.pbs
mv wrfvar_output wrfvar_output_d03
```
