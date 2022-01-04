# Your Directories

To make sure that you'll be able to follow the wiki make sure that the command below echos your username. 

`echo $USER`

For now you can use both directories: 
* `/lus/home/$USER` is a permanent workspace.
* `/lus/scratch/$USER` is a temporary workspace. 

# Setting the environment
When logging in you should be automatically in `/lus/home/$USER`. To set up the environment: 
 
`vi .bashrc`

Add the following lines to the script: 

`module load miniconda3 `

`source activate ncl_stable`

`module load ncview`

`module load cray-netcdf`

`module load cray-hdf5`

After saving the changes execute the file by using: 

`. ~/.bashrc`


To enable others to view your directory:
