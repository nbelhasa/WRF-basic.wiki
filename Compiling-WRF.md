To compile go to scratch:

```
cd /lus/home/$USER
mkdir wrf
cd wrf
mkdir code
cd code
```

Copy zipped file:

```
cp /lus/home/chengw/wrf/ft/RALV4.2.2R0_with_WRFCHEM_opt46.tar /lus/home/$USER/wrf/code/
cd /lus/scratch/$USER
cp /lus/home/chengw/wrf/ft/RALV4.2.2R0_with_WRFCHEM_opt46.tar .
```

Unzip:

```
tar -xvf  RALV4.2.2R0_with_WRFCHEM_opt46.tar
rm -rf RALV4.2.2R0_with_WRFCHEM_opt46.tar
mv RALV4.2.2R0_with_WRFCHEM_opt46 wrfbase
```
The last command `mv RALV4.2.2R0_with_WRFCHEM_opt46 wrfbase` is used to rename the directory to wrfbase. for example: To rename file A to file A1 use `mv A A1`



Go to the directory and open the file:

```
cd wrfbase
```

```
vi compile_wrf.sh
```

A few alterations have been made [HERE](https://github.com/nbelhasa/WRF-basic/blob/main/compile_wrf.sh) or refer to the lines bellow: 
```
#./clean -a

#rm -rf compile_real.log
./configure
#./configure << EOF
#$conf
#1
#EOF
./compile em_real &> compile_real.log
./compile em_real
```

After you're done use the command below to execute the script: 
(mpirun -np 10 *) this means that 10 processors are going to be used to complete this task in a shorter amount of time 

```
mpirun -np 10 ./compile_wrf.sh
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


