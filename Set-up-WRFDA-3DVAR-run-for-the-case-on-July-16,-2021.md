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

ERROR HERE: 

```
lib-4051 : UNRECOVERABLE library error
  The file must not exist prior to OPEN if STATUS is 'NEW'.

Encountered during an OPEN of unit 11
Fortran unit 11 is not connected
Aborted (core dumped)
```



Run metgrid
