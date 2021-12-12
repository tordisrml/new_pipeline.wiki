# Estimation of breeding values
[DMU](https://dmu.ghpc.au.dk/dmu/DMU/Doc/Current/dmuv6_guide.5.2.pdf) is used to estimate breeding values (DMU5). A new year-month directory should be created for each run. To run DMU you need a data file, a pedigree file and a DIR file. The DIR file inclues all information DMU needs to run estimations. In in each trait folder you also need _dmu1.sh_ and _dmu5.sh_. At the moment DMU needs to be run manually for each trait.

To run DMU in each trait folder:
1. sudo bash dmu1.sh
2. sudo bash dmu5.sh

DIR files and parameter files can be found [here](https://github.com/tordisrml/new_pipeline/tree/main/dir)

An animal-model is used in all traits. Phantom group parents are used. Inbreeding is not used. 

         Type of analyse              :  12 (BLUE & BLUP - DMU5)
         Method for computation       :   2 (PRECOND. CONJUGATE GRADIENT)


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
* _**Milk yield 1**_
* _**Milk yield 2**_
* _**Milk yield 3**_
* Days in milk
* Herd
* Calving month
### Model description 
Three trait model, see below for description of the first trait, milk 1:

                                                Model description (detailed)
                                                ----------------------------
                  
                                  Trait                         Model
                                  --------   ---------------------------------------------------------------------
                 Trait / effect :  mjolk1   = bu-ar + cac  + tdmonth + htd  + ID   + ID   + lp1  + lp2  +          
                 Type           :  NOR        F       F      F         R      R      R      FR     FR              
                 Input no.      :  R6         I2      I4     I5        I3     I1     I1     R1     R2              
                 Random mat. no.:                                      1      2      3                             
  
                                              lp3  + lp4  + wil  + lp1(ID) +      lp1(ID) +                        
                                              FR     FR     FR     RR             RR                               
                                              R3     R4     R5     R1(I1)         R1(I1)                           
                                                   2              3                                
  
                                              wil(ID) +      wil(ID) +      e                                      
                                              RR             RR             R                                      
                                              R5(I1)         R5(I1)                                                
                                              2              3                                                     
  

### Heritability 
Heritability (diagonal), genetic correlation (below diagonal) and environmental correlation (above diagonal) for whole lactation yields based on results of a test-day random regression model (from study mentioned above):

                  MY1    MY2    MY3
            MY1  0.43   0.40   0.30
            MY2  0.93   0.34   0.43
            MY3  0.86   0.94   0.33
  
## Fat yield
Data used is _tdm2.dat_. Columns in data are:
* Code ID
* Herd * year * season 
* Herd * test day * season 
* Age at calving
* Month of test day
* LP1 (Legendre polynomials)
* LP2
* LP3
* LP4
* Wilmink
* _**Fat yield 1**_
* _**Fat yield 2**_
* _**Fat yield 3**_
* _**Protein yield 1**_
* _**Protein yield 2**_
* _**Protein yield 3**_
* _**Fat % 1**_
* _**Fat % 2**_
* _**Fat % 3**_
* _**Protein % 1**_
* _**Protein % 2**_
* _**Protein % 3**_
* _**SCS 1**_
* _**SCS 2**_
* _**SCS 3**_
* Days in milk
* Herd
* Calving month
### Model description 
Three trait model, see below for description of the first trait, fat yield 1:

                                                Model description (detailed)
                                                ----------------------------                                   
  
                                  Trait                         Model
                                  --------   ---------------------------------------------------------------------
                 Trait / effect :  FY1      = hys  + cac  + tdmonth + htds  + ID   + ID   + lp1  + lp2  +           
                 Type           :  NOR        F      F      F         R      R      R      FR     FR               
                 Input no.      :  R6         I2     I4     I5        I3     I1     I1     R1     R2               
                 Random mat. no.:                                     1      2      3                              
  
                                              lp3  + lp4  + wil  + lp1(ID) +      lp1(ID) +                        
                                              FR     FR     FR     RR             RR                               
                                              R3     R4     R5     R1(I1)         R1(I1)                           
                                                                   2              3                                
  
                                              wil(ID) +      wil(ID) +      e                                      
                                              RR             RR             R                                      
                                              R5(I1)         R5(I1)                                                
                                              2              3                                                     

### Heritability 
Heritability (diagonal), genetic correlation (below diagonal) and environmental correlation (above diagonal) for whole lactation yields based on results of a test-day random regression model (from study mentioned above):

                  FY1    FY2    FY3
            FY1  0.39   0.39   0.28
            FY2  0.92   0.32   0.44
            FY3  0.86   0.92   0.36

## Protein yield
Same as fat yield. 

### Heritability 
Heritability (diagonal), genetic correlation (below diagonal) and environmental correlation (above diagonal) for whole lactation yields based on results of a test-day random regression model (from study mentioned above):

                  PY1    PY2    PY3
            PY1  0.41   0.44   0.30
            PY2  0.94   0.35   0.48
            PY3  0.87   0.95   0.36

## Fat %
Genetic parameters estimated [here](https://www.rml.is/static/files/Nautgriparaekt/Fagrad/verkefni/innleiding_maelidagalikans_lokaskyrsla.pdf).
Data used is _tdm3.dat_. Columns in data are:
* Code ID
* Herd * year * season 
* Herd * test day * season 
* Age at calving
* Month of test day
* LP1 (Legendre polynomials)
* LP2
* LP3
* LP4
* Wilmink
* _**Fat % 1**_
* _**Fat % 2**_
* _**Fat % 3**_
* _**Protein % 1**_
* _**Protein % 2**_
* _**Protein % 3**_
* Days in milk
* Herd
* Calving month
### Model description 
Three trait model, see below for description of the first trait, fat % 1:

                                              Model description (detailed)
                                              ----------------------------
                                                                          
                
                                Trait                         Model
                                --------   ---------------------------------------------------------------------
               Trait / effect :  fp1      = hys  + cac  + tdmonth + htds  + ID   + ID   + lp1(hy) +               
               Type           :  NOR        F      F      F         R      R      R      FR                      
               Input no.      :  R6         I2     I4     I5        I3     I1     I1     R1(I2)                  
               Random mat. no.:                                     1      2      3                              
  
                                            lp2(hy) +      lp3(hy) +      wil(hy) +      lp1(ID) +               
                                            FR             FR             FR             RR                      
                                            R2(I2)         R3(I2)         R5(I2)         R1(I1)                  
                                                                                         2                       
  
                                            lp1(ID) +      lp2(ID) +      lp2(ID) +      lp3(ID) +               
                                            RR             RR             RR             RR                      
                                            R1(I1)         R2(I1)         R2(I1)         R3(I1)                  
                                            3              2              3              2                       
  
                                            lp3(ID) +      lp4(ID) +      e                                      
                                            RR             RR             R                                      
                                            R3(I1)         R4(I1)                                                

### Heritability 
Heritability (diagonal), genetic correlation (below diagonal) and environmental correlation (above diagonal) for whole lactation yields based on results of a test-day random regression model (from study mentioned above):

                  FP1    FP2    FP3
            FP1  0.68   0.50   0.40
            FP2  0.98   0.69   0.60
            FP3  0.97   0.98   0.65
                                              

## Protein %
Same as fat %. 

### Heritability 
Heritability (diagonal), genetic correlation (below diagonal) and environmental correlation (above diagonal) for whole lactation yields based on results of a test-day random regression model (from study mentioned above):

                  PP1    PP2    PP3
            PP1  0.76   0.33   0.34
            PP2  0.97   0.70   0.36
            PP3  0.95   0.98   0.70

## Somatic cell score
tdm2.dat is used. 
### Model description 
Three trait model, see below for description of the first trait, scs 1:

                                                Model description (detailed)
                                                ----------------------------
                                                            
  
                                  Trait                         Model
                                  --------   ---------------------------------------------------------------------
                 Trait / effect :  scs1     = hys  + cac  + burdman + htds  + ID   + ID   + lp1  + lp2  +           
                 Type           :  NOR        F      F      F         R      R      R      FR     FR               
                 Input no.      :  R18        I2     I4     I5        I3     I1     I1     R1     R2               
                 Random mat. no.:                                     1      2      3                              
  
                                              lp3  + lp4  + wil  + lp1(ID) +      lp1(ID) +                        
                                              FR     FR     FR     RR             RR                               
                                              R3     R4     R5     R1(I1)         R1(I1)                           
                                                                   2              3                                
  
                                              lp2(ID) +      lp2(ID) +      e                                      
                                              RR             RR             R                                      
                                              R2(I1)         R2(I1)                                                
                                              2              3                                                     
    
### Heritability 
Heritability (diagonal), genetic correlation (below diagonal) and environmental correlation (above diagonal) for whole lactation yields based on results of a test-day random regression model (from study mentioned above):

                  SCS1   SCS2   SCS3
            SCS1  0.23   0.36   0.21
            SCS2  0.87   0.23   0.41
            SCS3  0.70   0.85   0.21



## Fertility
Breeding value estimation for fertility traits are based on research by Þórdís Þórarinsdóttir. Read more about it[here](https://www.sciencedirect.com/science/article/pii/S1871141321002365?via%3Dihub). 

Data used is dmu_fertility.txt. Columns in data are:
* Code ID
* Herd * birth year
* Herd * calving year 1 
* Herd * calving year 2 
* Herd * calving year 3
* INS year * INS month h (heifers)
* INS year * INS month 1 (lact 1)
* INS year * INS month 2 (lact 2)
* INS year * INS month 3 (lact 3)
* Age at first INS
* Age at calving 1
* Age at calving 2
* Age at calving 3
* Technician of INS h
* _**CRh**_
* _**ICF1**_
* _**ICF2**_
* _**ICF3**_
* _**IFL1**_
* _**IFL2**_
* _**IFL3**_

A 7 trait model is used:

                                                       Model description (detailed)
                                                       ----------------------------                                                        
  
                                Trait                         Model
                                --------   ---------------------------------------------------------------------
               Trait / effect :  CRh      = H_BY + IYM0 + AGEi_h + tech_h + code_id + e                          
               Type           :  NOR        F      F      F        F        R         R                          
               Input no.      :  R1         I2     I6     I10      I14      I1                                   
               Random mat. no.:                                             1                                    
  
  
               Trait / effect :  ICF1     = HC1  + IYM1 + AGEc_1 + code_id + e                                   
               Type           :  NOR        F      F      F        R         R                                   
               Input no.      :  R2         I3     I7     I11      I1                                            
               Random mat. no.:                                    1                                             
  
  
               Trait / effect :  ICF2     = HC2  + IYM2 + AGEc_2 + code_id + e                                   
               Type           :  NOR        F      F      F        R         R                                   
               Input no.      :  R3         I4     I8     I12      I1                                            
               Random mat. no.:                                    1                                             
  
  
               Trait / effect :  ICF3     = HC3  + IYM3 + AGEc_3 + code_id + e                                   
               Type           :  NOR        F      F      F        R         R                                   
               Input no.      :  R4         I5     I9     I13      I1                                            
               Random mat. no.:                                    1                                             
  
  
               Trait / effect :  IFL1     = HC1  + IYM1 + AGEc_1 + code_id + e                                   
               Type           :  NOR        F      F      F        R         R                                   
               Input no.      :  R5         I3     I7     I11      I1                                            
               Random mat. no.:                                    1                                             
  
  
               Trait / effect :  IFL2     = HC2  + IYM2 + AGEc_2 + code_id + e                                   
               Type           :  NOR        F      F      F        R         R                                   
               Input no.      :  R6         I4     I8     I12      I1                                            
               Random mat. no.:                                    1                                             

### Heritabilities
         CRh  0.0167
         ICF1 0.0546
         ICF2 0.0809
         ICF3 0.0436
         IFL1 0.0245
         IFL2 0.0170
         IFL3 0.0250


## Conformation 
EBVs are estimated for 17 conformation traits. These traits have been used since 1994. Read more about it [here](http://www.landbunadur.is/landbunadur/wgsamvef.nsf/6d3d18e301de1f5e0025768c00561c33/eb0ed561d6790b1500256c300004364e?OpenDocument&Highlight=0,kynb%C3%B3tamat)

Columns in data file are:
* Code ID
* Herd * judging date
* Lactation
* Age at calving date 1
* Boldýpt
* Útlögur
* Yfirlína
* Malarbreidd
* Malahalli
* Malabratti
* Staða hækla hlið
* Staða hækla aftan
* Klaufhalli
* Júgurfesta
* Júgurband
* Júgurdýpt
* Spenalengd
* Spenaþykkt
* Spenastaða
* Mjaltir
* Skap

EBVs for all traits are estimated in a single 17 trait DMU5 run: Model for all traits are the same, see sample below:

                                                        Model description (detailed)
                                                        ----------------------------
                                                            
  
                                 Trait                         Model
                                 --------   ---------------------------------------------------------------------
                Trait / effect :  boldypt  = HdomsY + lact + AGEc_1 + code_id + e                                 
                Type           :  NOR        F        F      F        R         R                                 
                Input no.      :  R1         I2       I3     I4       I1                                          
                Random mat. no.:                                      1                                         

### Heritabilities
New genetic parameters have been calculated since the publishing of the article above.

                  Boldýpt           0.19057       
                  Útlögur           0.17255       
                  Yfirlína          0.17499        
                  Malarbreidd       0.22980        
                  Malahalli         0.20442        
                  Malabratti        0.10723       
                  Staða hækla h.    0.09397      
                  Staða hækla a.    0.08747     
                  Klaufhalli        0.07116      
                  Júgurfesta        0.15144      
                  Júgurband         0.10794      
                  Júgurdýpt         0.19628       
                  Spenalengd        0.28260         
                  Spenaþykkt        0.23212       
                  Spenastaða        0.12083     
                  Mjaltir           0.24620   
                  Skap              0.13423 

## Rank order
Columns in rank roder file:
* Code ID
* Year
* Mjaltaröð
* Gæðaröð

                                          Model description (detailed)
                                           ----------------------------                                               
  
                             Trait                         Model
                  --------   ---------------------------------------------------------------------
            Trait / effect :  mjaltaro = code_id + e                                                          
            Type           :  NOR        R         R                                                          
            Input no.      :  R1         I1                                                                   
            Random mat. no.:             1                                                                    
  
            Trait / effect :  gaedarod = code_id + e                                                          
            Type           :  NOR        R         R                                                          
            Input no.      :  R2         I1                                                                   
            Random mat. no.:             1                                                                    

### Heritabilities
         Mjtaltaröð 0.167
         Gæðaröð    0.167