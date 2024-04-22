# 00Cut_Folder: Select region of interest and make x calibration


## before start:

set etalon_constant (line 45 of the code)

etalon_constant = 1 if it is unknown

examples used for 3 inch Germanium etalon:

etalon_constant = 0.0163 (window 1a, 1b: 1300-1400 cm^-1)

etalon_constant = 0.01617 (window 2a: 2100 cm^-1)

## Start of the script
The script can be started as main (`__name__ == "__main__"`)
or function `cut_folder(0)` should be called from the module

Input:
-------------
on start select folder with LAS data with Qt open file dialog
the folder should not contain folders "sig" and "ref"

Interaction:
-------------
1) The script reads three channels of LAS data which ends with '_etalon.asc', '_reference.asc' '_signal.asc' and plot them

2) Select working range of the data (press `SPACE` at the cursor position at the beginning and at the end of the region)
![selection of region of interest](https://github.com/AvP-spec/ecQCLAS-spec-analysis/blob/main/screenshots/01_cut_and_callibrate/01_cut_and_callibrate-01-cut02.png)

The script will process all files in the folder. Correctness of the Zero line detection should be control. If zero line is incorrect, modification in the script should be made. 

![cut 5 measurements](https://github.com/AvP-spec/ecQCLAS-spec-analysis/blob/main/screenshots/01_cut_and_callibrate/01_cut_and_callibrate-01-cut06.png)

3) Select polynomial order for fitting middle line of etalon channel with `UP` and `DOWN` arrows and press `ENTER`.

The red line should cut the etalon signal approximately at the middle. Maximums of the etalon signal will be determined from points above the red line, minimums - below the red line. The presented implementation use both (maximum and minimum) for the calibration of the x scale.   

4) an etalon calibration graph will be shown. select polynomial order with `UP` and `DOWN` arrows and press `ENTER`.

For investigated experimental setup it was crucial select polynomial order larger then 9. The best practices was to use maximal order which software can fit. The polynomial order can be read from the screen and error appear when it is too high. 


![calibration curve ](https://github.com/AvP-spec/ecQCLAS-spec-analysis/blob/main/screenshots/01_cut_and_callibrate/01_cut_and_callibrate-01-cut03.png)

5) Control that min and max on etalon data was determined correctly and close all figures.

The algorithm of min and max finding was very stable and interactive mode was not implemented. 

![overview of the detected maximums and minimums ](https://github.com/AvP-spec/ecQCLAS-spec-analysis/blob/main/screenshots/01_cut_and_callibrate/01_cut_and_callibrate-01-cut04.png)  

![zum of etalon spectra](https://github.com/AvP-spec/ecQCLAS-spec-analysis/blob/main/screenshots/01_cut_and_callibrate/01_cut_and_callibrate-01-cut05.png)

Output:
-------------
data calibrated on relative wavenumbers are saved in folders ref and sig