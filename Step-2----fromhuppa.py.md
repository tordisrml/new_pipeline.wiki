# [1fromhuppa.py](https://github.com/tordisrml/new_pipeline/blob/main/1fromhuppa.py) program
This program prepares all data for DMU. Written by Þórdís Þórarinsdóttir in python. 

Program begins with importing all modules program uses. Some user defined functions are imported from [kynbotamat_module.py](https://github.com/tordisrml/new_pipeline/blob/main/kynbotamat_module.py). These functions are used by other programs. 

Also at the start of the program a few variables are defined as 0 or 1. This turn on or off certain parts of the program so parts can be run separately. 

## [control.txt](https://github.com/tordisrml/new_pipeline/blob/main/control.txt)
The program needs this text file to run. The program reads information about the data and the data preparation from the file. The control file is supposed to be edited befor each breeding value run (the program itself should not need to be edited). 

## Part 1 - DMU preparations
If variable prepfordmu is set to 1 program creates a new folder for current DMU run. Program then copies all dir and parameter files into separate trait files along with dmu1.sh and dmu5.sh. 

## Part 2 - preptdm
This part of the program reads information about TDM files from control file. The main TDM file is needed as well as new additional TDM data. Program combines the two files. 

Program sorts the Huppa pedigree file for TDM data preparations. 

### [preptdm.f](https://github.com/tordisrml/new_pipeline/blob/main/preptdm_5.f)
This Fortran program was written by Jón Hjalti Eiríksson. 

Program reads from control file. Program also reads two files where phantom group parents are defined. TDM file is read and program checks if yield/milk samples are OK. Fixed effects are created. 

Program reads the sorted pedigree file and creates a pedigree file for DMU called **dmuped.txt**. DMU can not read long ID numbers so all animals are given short code IDs for DMU runs. New IDs are written to separate file called **radnrkodi**. Also in radnrkodi is information for accuracy calculations for yield. 

Program writes data to 3 files used in DMU
1. tdm1.dat (milk yield evaluation)
2. tdm2.dat( fat and protein yield and somatic cell score evaluation)
3. tdm3.dat (Fat % and protein % evaluation) 

**radnrkodi** is used to get new IDs for all other trait files. **dmuped.txt** is used in all DMU runs. 
 
## Part 3 
All information about name of data files and columns in data should be here. Information about input data and output data. Some information is read from control file. 

## Part 4
Starts with program reading radnrkodi. 

All data created for DMU is put into the same file **dmu_data**

### fertilitydmu
If fertilitydmu variable is defined as 1 at start of program, a file for fertility DMU run is created. Program reads two files. First programs checks of calvings are in the correct order and if there are any faulty observations. The two files are merged. Program checks in what lactation the inseminations (INS) have occured. Faulty records are marked. Program find first and last INS and counts how many INS have occurred per lactation. If first INS occurs within 9 months records are excluded. 

Program creates new variables: **Age at first insemination, age at calving 1, 2 and 3, gestation length 1, 2 and 3, calving interval 1, 2 and 3.** Then the fertility traits are created:
* Interval from calving to first INS (lact 1, 2 and 3)
* Interval from first to last INS (lact 1, 2 and 3)
* Conception rate at first INS (heifers)

Next the program does a few checks and cleans the data. Fixed effects are created. Radnrkodi is used to get new IDs and a file for DMU is written. 

### confdm
If confdmu variable is set to 1, program creates a file for DMU conformation breeding values estimation. Program reads data file. A few variables not used in EBV estimation are dropped. Program cleans data and finds in which lactation the judging has occurred. Fixed effects created. Radnrkodi is used to get new IDs and a file for DMU is written. 

### rankorderdmu
If rankorderdmu variable is set to 1, program creates a file for DMU rank order breeding values estimation (Mjaltaröð and Gæðaröð. Program reads data file. Data is weird and python cannot distinguish some columns. Rows are read in as 1 string and the 3 columns needed are read from string: **ID, mjaltaröð, gæðaröð**. Radnrkodi is used to get new IDs and a file for DMU is written. 

### longdmu
If longdmu variable is set to 1, program created a file for DMU longecity breeding value estimation. 

## Part 5 - Plotting TDM data
If plottdm variable is set to 1 program takes tdm1.dat file and plots milk yield data. TD milk yield per lactation is summed for each cow and mean yield per lactation for each birth year is plotted. This is to check if TDM data looks OK. 

## Part 5 - Preparing for accuracy calculations for TDM
This part compiles and runs three Fortran programs written by JHE and ÁS. First program does some counting and writes out 3 files. Second program estimates accuracy for TDM and third program estimates accuracy for SCS. 
