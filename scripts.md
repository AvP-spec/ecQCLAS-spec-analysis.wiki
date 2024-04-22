# Description of the script folder. 

Data processing is splitted in 4 steps, each of them related to corresponded script. 

## 00Cut_Folder
First step of the data processing. Script allow to select region of interest and calibrate x scale in relative wavenumbers. The etalon constant should be setted inside the script file (00Cut_Folder_v111.py), otherwise default value will be used.  

## 01bg_folder 
Second step. Allow to select regions which are not affected by absorption and make polynomial fit of background (I<sub>0</sub>)  

## 02_x_shift
Coalining of several records to a spectral line maximum
(does not work with single measurement record)

## 03_integrate
Allow to determine absorbance (integral of the line profile) of a selected line. The results are printed to the screen. 

## test.py
temporally file for experiments. For transfer of the scripts from Spider to PyCharm it was necessary to adopt the call of QtFileOpenDialog. The file contain some hints about it.   

  