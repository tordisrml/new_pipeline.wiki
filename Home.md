# Welcome to the new_pipeline wiki!

This is the github page of the new pipeline for the breeding evaluation of Icelandic Dairy Cattle. 

Breeding values are estimated in DMU. 

Data preparation and collection of solutions are done in Fortran and Python. 
 
This wiki describes the data collected from Huppa, the programs that prepare the data for DMU and the programs that collect EBVs. 

## How to run this pipeline:
1. Download all data from Huppa. Put in to folder called **_"from_huppa"_**.
2. Edit **_control.txt_** file. Make sure all variables have correct names and year of scaling is correct. Control file should be in program dir. 
3. All parameter files should be in a directory called _**"dir"**_ in program directory. No editing should be necessary in dir files. 
4. Run **_"1fromhuppa.py_"**. All options in top of program should be set to 1. Check terminal to make sure gfortran has compiled preptdm.f program!
5. Wait for 1fromhuppa.py to finish all its tasks. Check TDM figure when finished to see if tdm data looks OK. If you want to see figures on screen you must install and launch Xming. 
6. Running DMU. Go to all DMU trait maps and run first "sudo bash dmu1.sh", wait for it to finish and then run "sudo bash dmu5.sh". It is possible to run all DMU estimations at the same time. They take 5 minutes (rank order) to 10 hours (conformation) to run.  
7. At some point before running final program you must go to directory dmu_data and run the three Fortran accuracy programs for TDM. To run type "./acc1" in terminal. First program takes some minutes. Then run "./acc2" and then "./acc2fr".
