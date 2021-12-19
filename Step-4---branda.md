# [2branda.py program](https://github.com/tordisrml/new_pipeline/blob/main/2branda.py)
This program prepares collects all data from DMU. Written by Þórdís Þórarinsdóttir in python.

Program begins with importing all modules program uses. Some user defined functions are imported from kynbotamat_module.py. These functions are used by other programs.

Also at the start of the program a few variables are defined as 0 or 1. This turn on or off certain parts of the program so parts can be run separately.

## Part 1
All information about name of data files and columns in data should be here. Information about input data and output data. Some information is read from control file.

Defines some functions used by this program.

## Part 2
In this part the program collects results from SOL files. By defult program should collect all results, scale them and then write to large result file, branda. If user wants to collect results separatly and write to smaller files this can be changed at top of program.

Yield results are collected with an user defined imported function based on code from Egill Gautason. 

Other results are collected by functions in program written by ÞÞ.

Program scales results with cows born 5 year in the past that have observations for each trait. 

## Part 3

In this part of the program results from separate dataframes (or files) are collected in one large file. 

A few extra variables are created (e.g. the total)

Results written to file - branda

## Part 4
This part writes out an excel file with results only for bulls owned by "Nautastöðin á Hesti". 

Program then takes results from branda file and plots two figures and saves them. 
First figure shows a regression on birth year for a few chosen traits. 
Second figure shows mean EBVs by birth year for many traits and lactations. 
