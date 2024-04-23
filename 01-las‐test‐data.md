# Description of the test data

Single measurement consist of three files recorded simultaneously:

`etalon` - a spectrum of Fabry-Perot interferometer for linearization of x scale of the recorded spectra

`signal` - a spectrum  of the medium under investigation 

`reference` - a spectrum  of a know gas for identification of the recorded spectral region


![example of etalon, signal and reference signals](https://github.com/AvP-spec/ecQCLAS-spec-analysis/blob/main/screenshots/01_cut_and_callibrate/01_cut_and_callibrate-01-cut01.png)


Each measurement was repeated 5 times, one such record presented in folder `.\las-test-data\D01_2022_03_15\01\w1351p2\`.
For verification that scripts can work with a single file, three related files was copied in `.\las-test-data\D01_2022_03_15\`.
Scripts saves processed files in new folders at the path of the original data, that was convenient for data analysis.
Before start of the scripts all additional folders in `.\las-test-data\` should be removed.  
![package data structure](https://github.com/AvP-spec/ecQCLAS-spec-analysis/blob/main/screenshots/structure/00Structure.png)

  


