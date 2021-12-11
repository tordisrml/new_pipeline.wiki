# [1fromhuppa.py](https://github.com/tordisrml/new_pipeline/blob/main/1fromhuppa.py) program
This program prepares all data for DMU. Written by Þórdís Þórarinsdóttir in python. 

Program begins with importing all modules program uses. 

Also at the start of the program a few variables are defined as 0 or 1. This turn on or off certain parts of the program so parts can be run separately. 

## [control.txt](https://github.com/tordisrml/new_pipeline/blob/main/control.txt)
The program needs this text file to run. The program reads information about the data and the data preparation from the file. The control file is supposed to be edited befor each breeding value run (the program itself should not need to be edited). 

## Part 1 - preptdm
This part of the program reads information about TDM files from control file. The main TDM file is needed as well as new additional TDM data. Program combines the two files. 

Program sorts the Huppa pedigree file for TDM data preparations. 

### [preptdm.f](https://github.com/tordisrml/new_pipeline/blob/main/preptdm_5.f)
This Fortran program was written by Jón Hjalti Eiríksson. 


