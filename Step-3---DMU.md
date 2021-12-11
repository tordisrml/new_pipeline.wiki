# Estimation of breeding values
[DMU](https://dmu.ghpc.au.dk/dmu/DMU/Doc/Current/dmuv6_guide.5.2.pdf) is used to estimate breeding values (DMU5). A new year-month directory should be created for each run. To run DMU you need a data file, a pedigree file and a DIR file. The DIR file inclues all information DMU needs to run estimations. In in each trait folder you also need _dmu1.sh_ and _dmu5.sh_. At the moment DMU needs to be run manually for each trait.

To run DMU in each trait folder:
1. sudo bash dmu1.sh
2. sudo bash dmu5.sh

DIR files and parameter files can be found [here](https://github.com/tordisrml/new_pipeline/tree/main/dir)

An animal-model is used in all traits. Phantom group parents are used. Inbreeding is not used. 

## Milk yield
Breeding value estimation for all yield traits are based on research by Jón Hjalti Eiríksson. Read more about it [here](https://ias.is/wp-content/uploads/2019/03/IAS-2019-1-JHEiriksson_ASigurdsson_GJohannesson_EEythorsdottir-002.pdf) and [here ](https://ias.is/wp-content/uploads/2019/09/IAS-2019-4-JEiriksson_ASigurdsson_GJohannesson_EEythors_31-41.pdf).
A random regression (RR) test-day model is used for all yield traits. 

Data used is _tdm1.dat_. Columns in data are:
* Code ID
* Herd * year
* Herd * test day
* Age at calving
* Month of test day
* LP1 (Legendre polynomials)
* LP2
* LP3
* LP4
* Wilmink
* _**Milk 1**_
* _**Milk 2**_
* _**Milk 3**_
* Days in milk
* (Herd)
* (Calving month)


## Fat yield


## Protein yield


## Fat % 


## Protein %


## Somatic cell score


## Fertility


## Conformation 


## Rank order