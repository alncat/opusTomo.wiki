**The content below is just for backup purpose, which may not be compitable with the latest version of OPUS-ET.**
# prepare data <a name="preparation"></a>

**Data Preparation Guidelines:**
1. **Cryo-ET Dataset:** The form of inputs of OPUS-ET is similar to the inputs required for subtomogram averaging in Relion 3.0.8, which consists of subtomograms and the CTF parameters of tilts for each subtomogram in a starfile. Ensure that the cryo-ET dataset is stored as separate subtomograms in directory. A good dataset for tutorial is the S. pombe which is available at https://empiar.pdbj.org/entry/10180/ (It contains the coordinates for subtomograms and tilt alignment parameters for reconstructing tomograms.) We also have a script adapted from Relion for preparing the subtomograms and ctf starfiles. It is named as *relion_ctf_prepare.py* in the root folder of this repository or in the google drive https://drive.google.com/drive/folders/1FcF1PC-0lY2C6DP0zP7K7qhcz_ltn5t-?usp=sharing. You can follow the detailed data preparation process in this paper: https://www.nature.com/articles/nprot.2016.124 or the instruction below.

2. **Subtomogram averaging/Template matching Result:** The program requires a subtomogram averaging or template matching results, where the pose of subtomogram is determined, which should not apply any symmetry and must be stored as a Relion STAR file.

   In more details, the data preparation process commonly consists of **subtomogram extraction, ctf reconstruction, and subtomogram averaging**.
Commonly, the data should organized as: using separate directories to store each tomogram and its corresponding micrographs, the coordinate files for subtomograms from a tomogram are put in the directory of that tomogram, and the CTF estimation results are put in the same directory as the tomogram, which looks like:
```
ls -1 TS_026_Imod/
ctfplotter.com
ctfplotter.defocus
newst.com
tilt.com
TS_026_st.ali
TS_026_st.aln
TS_026_st.coords
TS_026_st.mrc
TS_026_st.mrcs
TS_026_st.order
TS_026_st.tlt
TS_026_st.xf
TS_026_st.xtilt
```
TS_026_st.mrc is the tomogram, which can be reconstrcuted using AreTOMO with the script ```recon.sh``` which was shared in https://drive.google.com/drive/folders/1FcF1PC-0lY2C6DP0zP7K7qhcz_ltn5t-?usp=sharing, (Link the tomogram to this directory and this name! It's recommended to use AreTOMO with commit hash f7d1d44c6cb68756be4776b4c3a79a02f491e278, you can checkout this commit using ```git checkout f7d1d44c6cb68756be4776b4c3a79a02f491e278``` This version of AreTOMO can produce all required files for working with IMOD). TS_026_st.mrcs is the tilt series stack, TS_026_st.ali is the aligned tilt series stack (mainly used for CTF estimation),
TS_026_st.xf is the alignment parameter for IMOD, TS_026_st.tlt records the tilt angles for each tilt in tilt series stack, 
TS_026_st.order records the tilt angle and its corresponding exposure dose (You can create a fake one with exposure dose being the index of tilt frame). For example,
```
-30 15.00000000000000000000
-28 14.00000000000000000000
-26 13.00000000000000000000
-24 12.00000000000000000000
-22 11.00000000000000000000
-20 10.00000000000000000000
-18 9.00000000000000000000
-16 8.00000000000000000000
-14 7.00000000000000000000
-12 6.00000000000000000000
-10 5.00000000000000000000
-8 4.00000000000000000000
-6 3.00000000000000000000
-4 2.00000000000000000000
-2 1.00000000000000000000
0 0
2 1.00000000000000000000
4 2.00000000000000000000
6 3.00000000000000000000
8 4.00000000000000000000
10 5.00000000000000000000
12 6.00000000000000000000
14 7.00000000000000000000
16 8.00000000000000000000
18 9.00000000000000000000
20 10.00000000000000000000
22 11.00000000000000000000
24 12.00000000000000000000
26 13.00000000000000000000
28 14.00000000000000000000
30 15.00000000000000000000
```
TS_026_st.coords records the coordinate of subtomograms (which is picked by DeePiCt or PyTOM). PyTOM features a user-friendly GUI! 
For PyTOM template matching result, you need to first convert the particle picking result in xml file to star file using ```conv.sh``` in the shared google drive folder.
The starfile then contains the orientation of each subtomogram, which allows further filtering using OPUS-ET. An example starfile is of the form,
```
data_

loop_
_rlnCoordinateX #1
_rlnCoordinateY #2
_rlnCoordinateZ #3
_rlnMicrographName #4
_rlnMagnification #5
_rlnDetectorPixelSize #6
_rlnGroupNumber #7
_rlnAngleRot #8
_rlnAngleTilt #9
_rlnAnglePsi #10
```

You also need to convert the starfile to **coords** file using the scrip "star2csv.py" in the shared google drive folder (Pay attention to the bin size of tomogram where subtomograms are extracted, make sure the
 the scale of final coordinate match with the size of tomogram using ```factor``` variable in the script). 
You can then move the **coords** files to the respective tilt series micrograph folders.
Finally, you need to combine the starfile for each tilt series into a single starfile.

In the subtomogram extraction phase, you should have the picked coordinates (from PyTOM or DeePiCt), and tomograms. Put the coordinate files into the same directory as the tomogram. The subtomograms can be extracted by RELION 3.0.8 using the command
```
relion_preprocess --coord_suffix .coords --coord_dir ./ --part_dir Extract/extract_tomo/ --extract --bg_radius 44 --norm --extract_size 128 --i all_tomograms.star
```
where --coord_suffix specifies the suffix of coordinate files, --coord_dir ./ tells relion_preprocess that the coords files are in the same folder as the tomogram, --part_dir specifies the output directory for subtomograms, --bg_radius specifies the radius for circle mask, --extract_size specifies the size of subtomogram, and --i specifies the starfile with the path of tomograms, which has the following contents:
```
data_
loop_
_rlnMicrographName
tilt1_are_Imod/tilt1.mrc
tilt2_are_Imod/tilt2.mrc
tilt3_are_Imod/tilt3.mrc
tilt4_are_Imod/tilt4.mrc
tilt5_are_Imod/tilt5.mrc
tilt6_are_Imod/tilt6.mrc
tilt7_are_Imod/tilt7.mrc
tilt8_are_Imod/tilt8.mrc
tilt9_are_Imod/tilt9.mrc
tilt10_are_Imod/tilt10.mrc
tilt11_are_Imod/tilt11.mrc
tilt12_are_Imod/tilt12.mrc
```

In the ctf reconstruction phase, you should have the picked coordinates, the tilt angle for each tilt in the tilt series with suffix '.tlt' (This will be generated by AreTOMO automatically), the exposure for each tilt image with suffix '.order', and the defocus for each tilt image estiamted by ctfplotter with name 'ctfplotter.defocus'. The ctfplotter.defocus file is in the micrograph folder. The ctf estimation is done by **ctfplotter**. We provided an example configuration file for **ctfplotter** which is named as ctfplotter.com in https://drive.google.com/drive/folders/1FcF1PC-0lY2C6DP0zP7K7qhcz_ltn5t-?usp=sharing. 
Firstly, we need to create an aligned stack in the micrograph directory using **newstack** from IMOD, ```newstack -pa newst.com```, which will generate a file with suffix **.ali**, e.g., TS_026_st.ali.
The ctf estimation can then be performed by ```ctfplotter -pa ctfplotter.com```. An example defocus file is of the form,
```
1       0       0.0     0.0     0.0     3
40      40      -60.00  -60.00   3416.3  3248.6   88.22
39      39      -57.00  -57.00   3632.9  3484.6   88.70
36      36      -54.00  -54.00   3931.3  3782.7   87.20
35      35      -51.00  -51.00   3823.0  3746.1  -65.90
32      32      -48.00  -48.00   3799.6  3776.4  -39.16
31      31      -45.00  -45.00   3783.6  3750.9  -38.99
28      28      -42.00  -42.00   3805.5  3776.0  -24.21
27      27      -39.00  -39.00   3821.9  3797.4  -17.51
24      24      -36.00  -36.00   3815.9  3808.4   -7.63
23      23      -33.00  -33.00   3840.8  3833.9  -15.56
20      20      -30.00  -30.00   3817.2  3805.1  -60.19
19      19      -27.00  -27.00   3828.3  3814.3  -74.87
16      16      -24.00  -24.00   3818.8  3808.5  -82.24
15      15      -21.00  -21.00   3827.9  3811.8  -84.89
12      12      -18.00  -18.00   3846.8  3797.1  -87.33
11      11      -15.00  -15.00   3844.1  3784.1   86.43
```
where, the last four columns are tilt angle, defocus u, defocus v, astigmatism, respectively.

When defoci of all tilt series are estimated. You can then have a look at the ```relion_ctf_prepare.py``` and set the parameters according to your experimental settings (**There is a version compatible with python3 in the google drive**). When all these inputs are ready and the parameters are properly set in ```relion_ctf_prepare.py``` , you can generate the per-particle corrected CTF using 
```
python relion_ctf_prepare.py
```
This script will output the starfiles for the CTFs of subtomograms, and the starfile with all subtomograms' locations. 

**For template matching result from PyTOM, you need to combine the starfile generated by ```relion_ctf_prepare.py``` and the starfile converted by pyTOM which 
contains subtomogram ortientations.** You can do this by assigning the ```rlnAngleRot, rlnAngleTilt, rlnAnglePsi``` columns in the starfile for template matching result
to the starfile generated by ```relion_ctf_prepare.py```. The operations on starfile can be conveniently handled by starpy at https://github.com/fuzikt/starpy. This starfile with 
all orientation information can be used to train OPUS-ET! The block below shows the necessary columns in the combined starfile.
```
data_

loop_
_rlnMicrographName #1
_rlnCoordinateX #2
_rlnCoordinateY #3
_rlnCoordinateZ #4
_rlnImageName #5
_rlnCtfImage #6
_rlnMagnification #7
_rlnDetectorPixelSize #8
_rlnAngleRot #9
_rlnAngleTilt #10
_rlnAnglePsi #11
```

**Correctness check**:

OPUS-ET mainly assumes the tomogram is reconstructed by the weighted backprojection (WBP) algorithm in Aretomo. The underlying principle for WBP can be referred to the note (https://static1.squarespace.com/static/56b6357e01dbaea0266fe701/t/56edae5237013bc012524a8d/1458417249296/Tomography+Interpreted+as+a+Filtered+Back+Projection+-+Martin+Nilsson.pdf#page=17.19), which gives the detailed mathamtical derivation for inverse Radon transform. 
The tilt image will be first multiplied with $`cos(\theta)`$, where $`\theta`$ is the tilt angle, to account the tilt-dependent effective sample thickness.
The fourier transform of tilt image will be multiplied with R-weight (r or $`r*(0.55 + 0.45 cos(2\pi r)`$) in Aretomo, where r is the modulus of frequency vector), then performed an inverse fourier transform and backproject according to its tilt angle. Aretomo's output has the same convention as IMOD's though Aretomo goes through a series of transformations.
It is worthing noting that the tilt angle for CTF is inverted in ```relion_ctf_prepare.ctf``` to accommodate Relion's backprojection convention. Aretomo's backprojection convention can be checked in their source code here: https://github.com/czimaginginstitute/AreTomo2/blob/e9f89413352511f6cac0974a93fd6ff21b9c4129/Recon/GBackProj.cu#L31). 
This convention will make negative tilt angle locate at positive z axis.
Aretomo reconstruct tomogram in real space. Moreover, it flipped z axis after backprojection to make the tomogram match with IMOD's convention. Check
https://github.com/czimaginginstitute/AreTomo2/blob/e9f89413352511f6cac0974a93fd6ff21b9c4129/Recon/CDoWbpRecon.cpp#L130

The 3DCTF reconstruction is performed by compute_3dctf in ```ctf.py``` in OPUS-ET. You can check the rot_2d in ```lie_tools.py``` to learn the notation of rotation in OPUS-ET. 
OPUS-ET make positive x axis rotate to negative z axis under negative tilt angle, which can be expressed as $`x' = R(\theta_{Imod})x`$, where x' is the coordinate after tilting, R is the rotation matrix using normal definition as in ```lie_tools.rot_2d```, and x is the original coordinate in tomogram. (the tilt angle is inverted once again in ```ctf.py```, so it revert to the original tilt angle in IMOD's convention). However, the defocus gradient, i.e., which part of x axis has higher underfocus with negative tilt angle, might be trickier! (You can check whether the negtive x axis or positive x axis swings to higher underfocus under negative tilt angle by estimating the defoci of left or right part. If the negative x axis swings to higher underfocus, then positive z axis has larger underfocus, vice versa. I am preparing a script for checking this!) 
Lastly, the correctness of 3DCTF can be checked by saving the 3DCTF reconstruction, and compare its missing wedge w.r.t the missing wedge of extracted subtomograms. Make sure they look similar! Uncomment these lines https://github.com/alncat/opusTomo/blob/3a6b4efb51d57aa8e8108a729c87f8a2e0555526/cryodrgn/models.py#L707 https://github.com/alncat/opusTomo/blob/77c91475ade5e828b07646ae8fdcdee151572314/cryodrgn/models.py#L1816 to write out fourier transform of subtomogram and CTF reconstructions.

<img width="450" alt="image" src="https://github.com/alncat/opusTomo/assets/3967300/70c7703b-6676-44fc-9b6c-5ccdac7736f5">

This is the fourier transform of a subtomogram and the corresponding 3DCTF for TS_041 in S. pombe dataset. You can see that the missing wedges of these two match. 

The per-particle 3DCTF correction implemented in relion_ctf_prepare.py is very rudimentary. I am preparing a more accurate per-particle 3DCTF correction now.

To perform subtomogram averaging using RELION 3.0.8, you should also reconstruct the CTF volume (though this is not required for training OPUS-ET). The python script relion_ctf_prepare.py will output a script name ```do_all_reconstruct_ctfs.sh```, you can reconstruct ctfs using

```
sh do_all_reconstruct_ctfs.sh 128
```
where 128 represents the size of subtomogram. To speed up calculation, you can split the script into multiple files, and execute them independently. 
OpusTOMO reads the starfile for the CTF of subtomogram and reconstruct a 3DCTF ad hoc. Hence, you can also use the per-particle CTF estimated by other programs as long as it is stored as a per-particle STAR file.

Finally, you can perform subtomogram averaging using RELION and the following command:

```
mpirun -n 7  --oversubscribe  --bind-to none --mca btl '^openib' relion_refine_mpi --o Refine3D/jobdeep/run --auto_refine --split_random_halves --i all_subtomo.star --ref Refine3D/job002/run_class001.mrc --ini_high 40 --dont_combine_weights_via_disc --pool 3 --pad 2  --ctf --particle_diameter 337 --flatten_solvent --zero_mask --oversampling 1 --healpix_order 2 --auto_local_healpix_order 4 --offset_range 6 --offset_step 2 --sym C1 --low_resol_join_halves 40 --norm --scale  --j 4 --firstiter_cc --free_gpu_memory 256 --gpu 0,1,2,3
```
Now, you should have all necessary files for structural heterogeneity analysis in OPUS-ET! Congratulations!
