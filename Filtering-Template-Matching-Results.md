OPUS-TOMO can be used to filter template matching (TM) results. 
In the following tutorial, you will learn how to filter TM results using the S. pombe tomogram.
The S. pombe tilt series and its alignment parameter are deposited in https://www.ebi.ac.uk/empiar/EMPIAR-10988/ .

We need to reconstruct the tomogram first.

## Tomogram Reconstruction
The tomogram reconstruction can be performed by aretomo. We recommend use aretomo with commit hash f7d1d44c6cb68756be4776b4c3a79a02f491e278. You can checkout this commit using 
```git checkout f7d1d44c6cb68756be4776b4c3a79a02f491e278```
and compile it.
The reconstruction is performed by Aretomo using the ```recon.sh``` script in https://drive.google.com/drive/folders/1FcF1PC-0lY2C6DP0zP7K7qhcz_ltn5t-?usp=sharing . Note that the scripts used in this tutorial are in this folder!
```
sh recon.sh TS_027
```
This setting in this script will reconstruct the tomogram in full size, which is named as ```TS_0xx_are.mrc```. The reconstruction will also create a folder ```TS_0xx_Imod```.
This folder contains the following contents,
```
ls -1 TS_026_Imod/
newst.com
tilt.com
TS_026_st.aln
TS_026_st.tlt
TS_026_st.xf
TS_026_st.xtilt
```
Link the tomogram TS_0xx_are.mrc into this folder using
```
ln -s TS_026_are.mrc TS_026_Imod/TS_026_st.mrc
```

Next, we can extract subtomograms using the template matching results.
To use the template matching results from PyTOM, you should convert it to STAR and coords file.

## Convert Template Matching Result to STAR and coords
The conversion from xml file to STAR can be performed by conv.sh in the shared google drive folder.
First, setting the pixelsize and binpytom to 3.37 and 4 in this case. Then execute,
```
sh conv.sh TS_0xx
```
We have provided the template matching results from pyTOM in STAR format directly in the folder 
https://drive.google.com/drive/folders/1xR_zD_nF9Hvw9S3nsjxxPR2DQmod3Fmu?usp=drive_link.

Next, you can extract the coordinates from the STAR file for each tilt series. This operation is 
performed by ```star2coords.py``` in the shared google drive. Execute the command,
```
python star2coords.py TS_0xx
```
This command will output ```TS_0xx_st.coords```. Move this file to the corresponding ```TS_0xx_Imod`` folder.
You now have the required files for subtomogram extraction.

## Subtomogram Extraction
Create a file named ```all_tomo.star``` which points to the tomograms where subtomograms to be extracted. 
This file has the following lines:
```
data_
loop_
_rlnMicrographName
metadata/TS_026_Imod/TS_026_st.mrc
metadata/TS_027_Imod/TS_027_st.mrc
metadata/TS_028_Imod/TS_028_st.mrc
metadata/TS_029_Imod/TS_029_st.mrc
metadata/TS_030_Imod/TS_030_st.mrc
metadata/TS_034_Imod/TS_034_st.mrc
metadata/TS_037_Imod/TS_037_st.mrc
metadata/TS_041_Imod/TS_041_st.mrc
metadata/TS_043_Imod/TS_043_st.mrc
metadata/TS_045_Imod/TS_045_st.mrc
```
Next, execute the command using ```relion_preprocess``` from Relion 3.0.8,
```
relion_preprocess --coord_suffix .coords --coord_dir ./ --part_dir Extract/extract_tomo/ --extract --bg_radius 48 --norm --extract_size 128 --i all_tomo.star
```
We then have all subtomograms in the folder ```Extract/extract_tomo```.

## CTF Estimation
Since OPUS-TOMO models 3DCTF during training, we also need to estimate the CTF before training.
The CTF estimation is done by ```ctfplotter``` from IMOD.
