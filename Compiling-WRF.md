To compile go to scratch:

```
cd /lus/scratch/$USER
mkdir wrf
cd wrf
```

Copy zipped file:

```
cp /lus/home/chengw/wrf/ft/RALV4.2.2R0_with_WRFCHEM_opt46.tar .
```

Unzip:

```
tar -xvf  RALV4.2.2R0_with_WRFCHEM_opt46.tar
rm -rf RALV4.2.2R0_with_WRFCHEM_opt46.tar
mv RALV4.2.2R0_with_WRFCHEM_opt46 wrfbase
```

Go to the directory and open the file:

```
cd wrfbase
```

```
vi compile_wrf.sh
```

A few alterations have been made [HERE](https://github.com/nbelhasa/WRF-basic/blob/main/compile_wrf.sh) follow this script (You can copy and paste this script or move it to replace the one you have)

After you're done use the command below to execute the script: 

```
./compile_wrf.sh
```
you will be prompted to choose an option. For now, choose `46` then you will be prompted to choose `1`. To skip this step you can remove the hash sign (#) in line 40 and 41

 The compilation will take more than an hour approximately. Open another terminal and go to the directory (/lus/scratch/$USER/RALV4.2.2R0_with_WRFCHEM_opt46) if everything is working correctly the log file (compile_real.log) should be increasing in size. 

After the process is complete you will find new .exe files in the (run) directory including
`wrf.exe`, `tc.exe`, `real.exe`, `ndown.exe`, ...

* wrf.exe (model executable)
* real.exe (real data initialization)
* ndown.exe (one-way nesting)
* tc.exe (for tc bogusing--serial only)

for idealized cases
* ideal.exe (ideal case initialization)


