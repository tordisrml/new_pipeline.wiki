# Welcome to the new_pipeline wiki!

## Step 1 - Data must be collected from Huppa

### Yield data
TDM data on milk, protein, and fat yield along with protein %, fat %  and somatic cell score collected from Huppa. Oldest data from 1995. Only newest data is collected because of the size of the data. Another reason is that in older parts of data in Huppa information about birthdate is missing. New data must be merged with older existing data file. 
Columns in file which is comma(,) seperated:
* ID
* Birth date
* Herd
* Lactation
* Test Day
* Milk yield
* Fat yield
* Protein yield
* Fat % 
* Protein %
* Somatic cell score
* Calving day
* (Next calving day)


### Fertility data
The fertility data is collected from Huppa. Period is selected and it starts 1. January 2008. Insemination data before 2008 is not considered reliable. The data comes in two files, tab seperated. 
One file with information about cows:
* ID
* Herd
* Birth date
* Culling date
* Calving date 1 
* Calving date 2 
* Calving date 3 
* Calving date 4 

And another file with information about inseminations. One row for each insemination. 
* ID
* Insemination date
* Technician 
* 'Comment'
* Lactation

### Conformation data
One data file, fixed width. Conformation traits are judge on a linear scale from 1-9.  Columns in datafile:
* ID
* Judging date
* Birth date
* Calving date 1
* Calving date 2
* ?
* Stærð
* Boldýpt
* Útlögur
* Yfirlína
* Malarbreidd
* Malahalli
* Malabratti
* Staða hækla hlið
* Staða hækla aftan
* Klaufhalli
* Júgurjafnvægi
* Júgurfesta
* Júgurband
* Júgurdýpt
* Spenagerð
* Spenalengd
* Spenaþykkt
* Spenastaða
* Spenaoddur
* Mjaltir
* Skap
* Aukaspenar
* Hæð
* Herd

### Rank order data
Data collected from Huppa, fixed width file. Mjaltaröð and Gæðaröð are the two traits collected from the datafile. 1)Mjaltaröð and 2)Gæðaröð are measured in Huppa where farmers are given a group of 5 1. lactation cows and rank them 1-5 in 1) milking order and 2)overall quiality of animal order. EBVs of Mjaltaröð are used in total index of animals. Gæðaröð is used to evaluate bulls and is not used in index. 