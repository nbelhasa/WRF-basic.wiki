# Your Directories

To make sure that you'll be able to follow the wiki make sure that the command below echos your username. 

```
echo $USER
```

For now you can use both directories: 
* `/lus/home/$USER` is a permanent workspace.
* `/lus/scratch/$USER` is a temporary workspace. 

# Setting the environment
When logging in you should be automatically in `/lus/home/$USER`. To set up the environment: 

```
vi .bashrc
```
Make sure you have those lines in your script 

```
module load miniconda3 
source activate ncl_stable
module load ncview
module load cray-netcdf
module load cray-hdf5
source /lus/home/$USER/METplus-tutorial/METplus-4.0.0_TutorialSetup.sh
export WORK=/lus/work/$USER/
export WORK_DIR=/lus/work/$USER/wrf
```
Include this line at the top of your script (all future directories created will be readable for others)

```
umask 022
```


After saving the changes execute the file by using: 


```
. ~/.bashrc
```


# chmod permissions
To enable others to view and copy files from your home directory: 


```
cd /lus/home/$USER
```

```
chmod go+rx -R *
```

To enable others to view and copy files from your scratch directory: 


```
cd /lus/scratch/$USER
```

```
chmod go+rx -R *

```

_**NOTE: NEVER USE chmod 777 YOU WILL RUIN EVERYTHING **_

Use this website for reference https://chmodcommand.com/


# Unzip 

to unzip file.gz

```
gzip -d file.gz
```

to unzip file.TAR

```
tar -xvf file.TAR
```

# Create log file 

Logging is important because log files show whether resources are performing properly and optimally. Log files can show important information such as the need for upgrades or areas for improvements in performance.
If you normally execute the command as `./something` and you want the output to be in `OUTPUT.log` use:

```
./SOMETHING &> OUTPUT.log
```

# View netCDF files

To view maps

```
ncview example.nc
```
Ncview is a visual browser for netCDF format files. Typically you would use ncview to get a quick and easy, push-button look at your netCDF files. You can view simple movies of the data, view along various dimensions, take a look at the actual data values, change color maps, invert the data, etc. 

To view headers

```
ncdump -h example.nc
```

The ncdump command-line utility converts netCDF data to human-readable form. [-h] is used to provide header information only, no data.

# Search from text files in directory

If you want to look for the word `example` in all of the text files: 

```
grep -insr "example" *
```