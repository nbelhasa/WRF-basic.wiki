Summary of the concept [HERE](https://github.com/nbelhasa/WRF-basic/blob/main/WRFDA.pdf)

Cold start produced [HERE](https://github.com/nbelhasa/WRF-basic/wiki/COLD-START:-Run-WRFDA-with-3-Hour-Cycle-at-2021071600Z-for-the-case-on-July-16,-2021)

# Create a working directory and set up analysis time at 2021071600
```
cd /lus/scratch/$USER/wrf/
mkdir 2021071603
cd 2021071603
```

# Run WPS
## Create a working directory

```
mkdir WRF_WPS
cd WRF_WPS
ln -sf /lus/archive/wrf/wrfda/CASE/wps/geo_em.d0* .
cp /lus/archive/wrf/wrfda/CASE/wps/link_grib.csh .
```

## Edit namelist and run ungrid

```
./link_grib.csh /lus/ftp/gfs/wrf/data/wrfda/CASE/DATA/gfs/*
cp /lus/archive/wrf/wrfda/CASE/namelist/namelist.wps namelist.wps 
ln -sf /lus/archive/wrf/wrfda/CASE/wps/Variable_Tables/Vtable.GFS  Vtable
ln -sf /lus/archive/wrf/wrfda/CASE/executables/ungrib.exe .
./ungrib.exe
```

## Run metgrid

```
cp -r /lus/archive/wrf/wrfda/CASE/wps/metgrid metgrid
ln -sf /lus/archive/wrf/wrfda/CASE/executables/metgrid.exe .
cp /lus/archive/wrf/wrfda/CASE/pbs/metgrid.pbs .
qsub metgrid.pbs 
```

# Run WRF REAL to produce wrfinput and wrfbdy
## Create a working directory

```
cd ..
mkdir WRF_REAL
cd WRF_REAL
ln -sf /lus/scratch/$USER/wrf/2021071603/WRF_WPS/met_em.d0* .
cp /lus/archive/wrf/wrfda/CASE/namelist/gribmap.txt .
```

## Edit namelist and run real

```
cp /lus/archive/wrf/wrfda/CASE/namelist/namelist.input_wrf namelist.input
ln -sf /lus/archive/wrf/wrfda/CASE/executables/real.exe .
cp /lus/archive/wrf/wrfda/CASE/pbs/real.pbs .
qsub real.pbs 
mv wrfbdy_d01  ../wrfbdy_d01_2021071603
mv wrfinput_d01 ../wrfinput_d01_2021071603
mv wrfinput_d02 ../wrfinput_d02_2021071603
mv wrfinput_d03 ../wrfinput_d03_2021071603
```

# Run WRFDA 3dvar with conventional observation data

## Create a working directory

```
cd ..
mkdir WRF_3DVAR
cd WRF_3DVAR
```

## Run OBSPROC

```
cp /lus/archive/wrf/wrfda/CASE/namelist/namelist.obsproc namelist.obsproc
cp /lus/archive/wrf/wrfda/CASE/namelist/obserr.txt .
ln -sf /lus/archive/wrf/wrfda/CASE/DATA/gts/obs.2021071603.clean ob.littler
ln -sf /lus/archive/wrf/wrfda/CASE/executables/obsproc.exe .
./obsproc.exe >& obsproc.out
```


## Run WRFDA 3DVAR for domain 1

```
cp /lus/archive/wrf/wrfda/CASE/namelist/LANDUSE.TBL .
cp /lus/archive/wrf/wrfda/CASE/namelist/namelist.input_d1 namelist.input
ln -sf /lus/archive/wrf/wrfda/CASE/BE/be.dat_d01 be.dat 
ln -sf obs_gts_2021-07-16_03:00:00.3DVAR ob.ascii
ln -sf /lus/scratch/$USER/wrf/2021071603/wrfinput_d01_2021071603 fg
ln -sf /lus/archive/wrf/wrfda/CASE/executables/da_wrfvar.exe .
cp /lus/archive/wrf/wrfda/CASE/pbs/3dvar.pbs .
qsub 3dvar.pbs
mv wrfvar_output wrfvar_output_d01_2021071603

```

## Run WRFDA 3DVAR for domain 2

```
cp /lus/archive/wrf/wrfda/CASE/namelist/namelist.input_d2 namelist.input
ln -sf /lus/archive/wrf/wrfda/CASE/BE/be.dat_d02  be.dat
ln -sf /lus/scratch/$USER/wrf/2021071603/wrfinput_d02_2021071603 fg
qsub 3dvar.pbs
mv wrfvar_output wrfvar_output_d02_2021071603

```

## Run WRFDA 3DVAR for domain 3

```
cp /lus/archive/wrf/wrfda/CASE/namelist/namelist.input_d3 namelist.input
ln -sf /lus/archive/wrf/wrfda/CASE/BE/be.dat_d03  be.dat
ln -sf /lus/scratch/$USER/wrf/2021071603/wrfinput_d03_2021071603 fg
qsub 3dvar.pbs
mv wrfvar_output wrfvar_output_d03_2021071603
```

# Run WRF forecast
## Create a working directory

```
cd ..
mkdir WRF_FCST
cd WRF_FCST
```

## Run WRF forecast

```
cp /lus/archive/wrf/wrfda/CASE/wrfrun/* .
cp /lus/archive/wrf/wrfda/CASE/namelist/namelist.input_wrf  namelist.input
ln -sf /lus/archive/wrf/wrfda/CASE/executables/wrf.exe  .
ln -sf /lus/scratch/$USER/wrf/2021071603/WRF_3DVAR/wrfvar_output_d01_2021071603 wrfinput_d01
ln -sf /lus/scratch/$USER/wrf/2021071603/WRF_3DVAR/wrfvar_output_d02_2021071603 wrfinput_d02
ln -sf /lus/scratch/$USER/wrf/2021071603/WRF_3DVAR/wrfvar_output_d03_2021071603 wrfinput_d03
ln -sf /lus/scratch/$USER/wrf/2021071603/wrfbdy_d01_2021071603 wrfbdy_d01
cp /lus/archive/wrf/wrfda/CASE/pbs/wrf.pbs .
qsub wrf.pbs 
mv wrfout*  ../.
```


