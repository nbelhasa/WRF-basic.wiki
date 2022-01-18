
Change directory and copy zipped file to your home directory for safe keeping
```
cd /lus/scratch/nalshamsi/wrf
cp /lus/home/ashalaby/WPS-4.2_mine.tar /lus/home/$USER/wrf/code/
```

Copy zipped file:
```
cp /lus/home/$USER/wrf/code/WPS-4.2_mine.tar .
```

Unzip:
```
tar -xvf  WPS-4.2_mine.tar
```

remove zipped file:
```
rm -rf WPS-4.2_mine.tar
```

Change directory 
```
mv WPS-4.2_mine wps

```

Create soft link
```
ln -sf /lus/scratch/$USER/wrf/wrfbase WRFV3
```
change directory and compile: 
(assuming this WRF compiled, check for wrf.exe and real.exe in main)
```
cd wps
```

go to compile.sh and uncomment the lines bellow:

``` 
#./clean -a
#./configure
## 34 is dmpar
#./configure << EOF
#34
#EOF
```
Save and execute:
```
./compile.sh
```
if you're prompted, enter the number `34`

The compilation will take approximately 3 to 10 minutes. After the compilation is done 3 new executables are created: 
* geogrid.exe  -> think **geo**graphical : define size/location of model domains and interpolate static terrestrial fields to simulation grids
* metgrid.exe  -> think **met**eorological : Horizontally interpolate meteorological fields (from ungrib) to simulation grids (defined by geogrid)
* ungrib.exe   -> think **un**+**grib** : Extract meteorological fields from GRIB files

After compilation, you need to re-do the steps [HERE](https://github.com/nbelhasa/WRF-basic/wiki/Compiling-WRF):
```
cd ../wrfbase
./compile_wrf.sh
```
you will be prompted to choose an option. For now, choose 46 then you will be prompted to choose 1. To skip this step you can remove the hash sign (#) in line 40 and 41
