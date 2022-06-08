To compile go to work:

```
cd /lus/home/$USER
mkdir wrf
cd wrf
mkdir code
cd code
```

Copy zipped file:

```
cp /lus/home/nalshamsi/wrf/code/RALV4.2.2R0_with_WRFCHEM_opt46.tar /lus/home/$USER/wrf/code/
cd /lus/work/$USER/
mkdir wrf
cd wrf
cp /lus/home/$USER/wrf/code/RALV4.2.2R0_with_WRFCHEM_opt46.tar .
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

A few alterations have been made [HERE](https://github.com/nbelhasa/WRF-basic/blob/main/compile_wrf.sh). duplicate the file and save. 

Compile WRF using this line 


```
./compile_wrf.sh
```
you will be prompted to choose an option. For now, choose `46` then you will be prompted to choose `1`. To skip this step you can remove the hash sign (#) in line 40 and 41

The compilation will take more than an hour approximately. Open another terminal and go to the directory (/lus/work/$USER/wrf/wrfbase) if everything is working correctly the log file (compile_real.log) should be increasing in size. 

After the process is complete you will find new .exe files in the (run) directory including
`wrf.exe`, `tc.exe`, `real.exe`, `ndown.exe`, ...

You can check by executing this line
```
ls */*exe
```

* wrf.exe (model executable)
* real.exe (real data initialization)
* ndown.exe (one-way nesting)
* tc.exe (for tc bogusing--serial only)

for idealized cases
* ideal.exe (ideal case initialization)


Create soft link (Symbolic link): A link is a pointer to a file. Creating links is a kind of shortcuts to access a file. Links allow more than one file name to refer to the same file, elsewhere. 

```
cd .. 
rm -rf WRFV3
ln -s /lus/work/$USER/wrf/wrfbase WRFV3
```
