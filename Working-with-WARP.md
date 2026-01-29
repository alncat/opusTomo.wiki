WARP (https://github.com/warpem/warp/￼) provides an excellent suite of tools for subtomogram reconstruction and per-particle CTF estimation. Combined with M, the WARP/M pipeline can generate high-resolution subtomogram averaging (STA) results by carefully modeling various experimental defects, such as specimen deformation and CTF variations.

By directly reading the subtomograms and corresponding STAR files produced by WARP, OPUS-ET integrates seamlessly with the WARP/M pipeline. In this context, OPUS-ET could effectively replace labor-intensive 3D classification, greatly accelerating the tomography workflow. It produces homogeneous subtomogram subsets that can reach high resolution in just a few rounds, substantially reducing manual effort and iteration time.

**Recommend software stack:**
- WARP, (reconstruction and refinement), (https://github.com/alncat/warp/tree/alncat)
- PyTOM (Template Matching and Visualization), (https://github.com/SBC-Utrecht/PyTom),
- IMOD (file format handling), (https://bio3d.colorado.edu/imod/)
- AreTOMO2(tilt series alignment) (https://github.com/czimaginginstitute/AreTomo2)
- Relion (file format handling and mask creation)

# Install Modified WARP
Our current training procedure requires input subtomograms without CTF correction and per-particle CTF parameters. To satisfy these requirements, we need to make a small modification to WARP so that it can export data in a format compatible with OPUS-ET.

For convenience, you can use my fork of WARP, which already contains the necessary changes on the alncat branch:
https://github.com/alncat/warp/tree/alncat
￼
```
git clone https://github.com/alncat/warp.git
cd warp
git checkout alncat
```

After confirming that you are on the alncat branch, you can install WARP from source by following the “Build Warp on Linux” instructions in the official WARP repository:
https://github.com/warpem/warp/￼

# Template Matching using pyTOM and Starfile Conversion
OPUS-ET is highly effective at recovering the macromolecule of interest from noisy template matching results, i.e., from subtomograms whose orientations have already been determined.

The overall template matching workflow using WARP is similar to the pipeline described here:
https://github.com/alncat/opusTomo/wiki/Filtering-Template-Matching-Results-from-PyTOM-and-Further-Refinement-in-WARP-M￼
The main difference is that WarpTools can now handle many of those steps for you.

## WarpTools workflow for tomogram reconstruction
A typical workflow looks like this:
1. Import tilt series into WARP and perform the standard preprocessing steps, following the WarpTools tilt-series quick-start guide:
https://warpem.github.io/warp/user_guide/warptools/quick_start_warptools_tilt_series￼
2. Proceed to ***tomogram reconstruction*** by importing alignment parameters from AreTOMO.

Here, we briefly walk through the WARPTools's workflow from import tilt series and alignments.

First of all, import frame series and estimate per-frame CTF (suppose they are in ```.mrc``` format and stored in ```frames/``` directory),

```
~/test/warp/Release/linux-x64/WarpTools create_settings --folder_data frames --folder_processing warp_frameseries --output warp_frameseries.settings --extension "*.mrc" --angpix 2.3124 --exposure 3.6025
```

```
~/test/warp/Release/linux-x64/WarpTools fs_motion_and_ctf --settings warp_frameseries.settings --m_grid 1x1x3 --c_grid 2x2x1 --c_range_max 7 --c_defocus_max 8 --c_use_sum --out_averages --out_average_halves
```

then, import tilt series,

```
~/test/warp/Release/linux-x64/WarpTools ts_import --mdocs mdocs/ --frameseries warp_frameseries --tilt_exposure 2.22 --min_intensity 0.3  --output tomostar
```

and create settings (suppose the tomogram is of dimension 4096x4096x2048),

```
 ~/test/warp/Release/linux-x64/WarpTools create_settings --output warp_tiltseries.settings --folder_processing warp_tiltseries --folder_data tomostar --extension "*.tomostar" --angpix 2.3124 --exposure 3.6025 --tomo_dimensions 4096x4096x2048
```

Secondly, export downsampled tilt stack and perform alignment in **AreTOMO**. Using the command,
```
~/test/warp/Release/linux-x64/WarpTools ts_stack --settings warp_tiltseries.settings --angpix 19.312
```
All tilt stacks are exported in ```warp_tiltseries/tiltstack```, which looks like

```
ls -ltr warp_tiltseries/tiltstack/20220718_TS_007/
total 33809
drwxr-xr-x 2 nifengyun mrics     4096 Jan 15 12:25 thumbnails
-rw-r--r-- 1 nifengyun mrics 34604032 Jan 15 12:26 20220718_TS_007.st
-rw-r--r-- 1 nifengyun mrics      209 Jan 15 12:26 20220718_TS_007.rawtlt
```

The alignment by **AreTOMO 2** can be performed using the follwing command,

```
~/soft/AreTomo2/AreTomo2 -InMrc $1.st -OutMrc $1_down.mrc -OutBin 1 -AngFile $1.rawtlt -OutImod 2 -VolZ 256 -Gpu 1 -AlignZ 100 -FlipVol 1 -FlipInt 1 -DarkTol 0.1 -Wbp 1
```
The meanings of arugments are explained in AreTOMO's manual (https://gensoft.pasteur.fr/docs/AreTomo/1.3.4/AreTomoManual_1.3.0_09292022.pdf).

The above command can only process one tilt series at a time. To process all imported tilt series, you can put the above command in a script ```recon.sh```, and put the following script in ```warp_tiltseries`` folder,

```
for dir in *.xml; do
    if [ -f "$dir"  ]; then
        base=`basename $dir .xml`
        echo $base
        cd tiltstack/$base
        sh ../recon.sh $base
        cd -
    fi
done
```
then execute it.

Thirdly, import the alignment parameters from **AreTOMO**, which are stored as ```warp_tiltseries/tiltstack/$TS/$TS.xf``` and ```warp_tiltseries/tiltstack/$TS/$TS.tlt``` to be recognized by **WarpTools**. You can copy them to the specified folder ```warp_tiltseries/tiltstack/$TS/```.

⚠️**Important**

It is worth noting that the convention of tilt angles of WarpTools and AreTOMO are different, i.e., the tilt angles of AreTOMO equals the 
negative of default tilt angles of WarpTools. The convention of tilt angles of WarpTools aligns with Relion's definition about rotation, while the convention of tilt angles of AreTOMO aligns with IMOD. Details can be found in https://www.dynamo-em.org//w/index.php?title=Tilt_angle_convention. Hence, the alignment parameters from AreTOMO might be in reverse order! 

The alignment parameters from AreTOMO are stored using asceding tilt angles, while WarpTools assumes a descending order!

 You need to compare
```warp_tiltseries/tiltstack/$TS/$TS.rawtlt``` with ```warp_tiltseries/tiltstack/$TS/$TS\_Imod/$TS\_st.tlt```,

If they are in reverse order, remember to reverse ```warp_tiltseries/tiltstack/$TS/$TS.tlt``` and ```warp_tiltseries/tiltstack/$TS/$TS.xf``` before importing, which can be done by

```
for dir in *.xml; do
    if [ -f "$dir"  ]; then
        base=`basename $dir .xml`
        echo $base
        cd tiltstack/$base
        tac $base\_Imod/$base\_st.tlt > $base.tlt
        tac $base\_Imod/$base\_st.xf > $base.xf
        cd -
    fi
done
```

Another possible case is that you have included ```--dont_invert``` when importing tilt series. Then the alignment parameters from AreTOMO is in the correct order (ascending) and can be copied directly (you **don't need to** use ```tac```), but the handness of tomogram reconstructed by WARP will be flipped! This is ok for further processing but you need to flip the handness of template before template matching.

Import alignment parameters by
```
 ~/test/warp/Release/linux-x64/WarpTools ts_import_alignments --settings warp_tiltseries.settings --alignments warp_tiltseries/tiltstack/ --alignment_angpix 19.312
```

Fourthly, estimate ctf (check WarpTools's tutorial) and reconstruct the tomograms,
Check the handness of CTF before estimation!
```
~/test/warp/Release/linux-x64/WarpTools ts_defocus_hand --settings warp_tiltseries.settings --check
```
If the result is 
```
Checking defocus handedness for all tilt series...
242/242, 00:00 remaining
Finished processing in 00:00:24
Average correlation: 0.982
The average correlation is positive, which means that the defocus handedness should be set to 'no flip'
```
You are good to go, **otherwise** execute ```~/test/warp/Release/linux-x64/WarpTools ts_defocus_hand --settings warp_tiltseries.settings --set_flip```
```
~/test/warp/Release/linux-x64/WarpTools ts_ctf --settings warp_tiltseries.settings --range_high 7 --defocus_max 8
~/test/warp/Release/linux-x64/WarpTools ts_reconstruct --settings warp_tiltseries.settings --angpix 19.312
```

## Template Matching using PyTOM
3. Once the tomograms have been reconstructed in WARP (with CTF correction applied), ***switch to PyTOM for template matching***, following the official tutorial:
https://github.com/SBC-Utrecht/PyTom/wiki/Template-matching￼


The resulting subtomograms and poses from PyTOM can then be passed into OPUS-ET, which filters and refines the template matching results to isolate a structurally homogeneous set of particles for downstream analysis.

A WARP project is organized as:
```
tomostar #directory containing starfiles with information for all tilt series
warp_tiltseries #directory with all tilt series
    TS_026.xml (#xml file storing metadata for this tilt series)
    TS_027.xml
    reconstruction #directory with all reconstructed tomograms
warp_frameseries #directory with all frames
26s # pyTOM project folder
m #directory for M refinement
```

Namely, we will create an additional directory which is parallel with ```warp_tiltseries``` for template matching in pyTOM.

After template matching on the reconstructed tomograms is complete, you should export the results from PyTOM's xml format to **STAR** format using PyTOM’s ```convert.py``` script. The template matching results are stored in ```04_Particle_Picking/Picked_Particles/``` as xml files. 

The detailed procedure is described in my template matching tutorial: (https://github.com/alncat/opusTomo/wiki/Filtering-Template-Matching-Results-from-PyTOM-and-Further-Refinement-in-WARP-M). 

The conversion is done by the command:
```
convert.py -f 04_Particle_Picking/Picked_Particles/particleList_TM_$1_down.xml --outname $1_down.star --pixelSize 3.37 --binPyTom 4 -o star
``` 
⚠️ Important: STAR file formatting

The STAR file exported by PyTOM often contains an extra blank line between the loop_ line and the first _rlnXXX header.
**You must remove this blank line manually (or via a script) for the STAR file to be compatible with OPUS-ET.**

Tomograms reconstructed by WARP typically have names ending in _<angpix>Apx.mrc, where the suffix encodes the pixel size.
The PyTOM particle list generated from template matching is usually named:
```
particleList_TM_${tilt_series_name}_${angpix}Apx_${species}.xml
```
where:
* ```${tilt_series_name}``` is the tilt series ID (e.g. TS_026),
* ```${species}``` is the macromolecular species name.

I usually convert xml file and remove the blank line using the script ```con.sh``` inside the pyTOM project folder:
```
convert.py -f 04_Particle_Picking/Picked_Particles/particleList_TM_$1_13.48Apx_$2.xml --outname $1_$2.star --pixelSize 3.37 --binPyTom 4 -o star
tail -n +6 $1_$2.star > tmp
head -n 4 $1_$2.star > tmphead
cat tmphead > $1_$2.star
cat tmp >> $1_$2.star
rm tmphead
rm tmp
```
```04_Particle_Picking``` is the directory in the pyTOM project folder. 
This script:
1. Runs convert.py to generate $1_$2.star from the PyTOM XML.
2. Removes the problematic blank line by:
> * Keeping the first 4 header lines,
> * Skipping line 5 (the blank line),
> * Appending the rest of the file from line 6 onward.

After this step, the resulting STAR file is structurally compatible with OPUS-ET.

⚠️ Making the STAR file compatible with WARP/M

To ensure that the STAR file also works with WARP/M, you must adjust the rlnMicrographName field to follow WARP’s naming convention:
* WARP/M expects tilt series to be named as:
```
{micrograph_name}.tomostar
```
* For example, for a tilt series TS_026, WARP/M will use:
```
TS_026.tomostar
```
You should therefore replace all rlnMicrographName values in the STAR file so that they match the corresponding ```{tilt_series_name}.tomostar``` strings that WARP/M uses (e.g. TS_026.tomostar, TS_027.tomostar, etc.).

OPUS-ET includes a set of commands for converting and manipulating starfiles,
```
dsdsh convert_pytom #convert pytom starfile with template matching result to warp's format
dsdsh convert_warp #convert warp/m refined particle starfile to relion's format
dsdsh convert_star #split star and convert *Angst fields to pixels
dsdsh combine_star #combine two starfiles
```

The conversion of ```rlnMicrographName``` field can be done by using the ```convert_pytom``` command in OPUS-ET,
```
dsdsh convert_pytom TS_026_26s.star TS_026
```
The convert starfile is named as ```TS_026_norm.star``` in this case.

Once the blank line is removed and rlnMicrographName is adjusted, the STAR file will be compatible with both OPUS-ET and the WARP/M pipeline. The STAR file looks like
```
data_

loop_
_rlnMicrographName #1
_rlnCoordinateX #2
_rlnCoordinateY #3
_rlnCoordinateZ #4
_rlnAngleRot #5
_rlnAngleTilt #6
_rlnAnglePsi #7
01082023_BrnoKrios_Arctis_WebUI_Position_25.tomostar    1627.252321     939.133189      424.467314      -63.369910      94.017460       -8.125550
01082023_BrnoKrios_Arctis_WebUI_Position_25.tomostar    864.293811      592.101179      304.000730      -147.392870     111.002900      147.730830
01082023_BrnoKrios_Arctis_WebUI_Position_25.tomostar    1545.726168     986.516898      455.844987      83.060590       123.536660      -101.644050
01082023_BrnoKrios_Arctis_WebUI_Position_25.tomostar    1172.570801     881.326418      382.463696      111.280770      46.353850       -28.428470
01082023_BrnoKrios_Arctis_WebUI_Position_25.tomostar    1146.314847     1078.076296     416.170143      -139.265150     111.801520      156.320790
01082023_BrnoKrios_Arctis_WebUI_Position_25.tomostar    855.026245      943.605196      352.550615      90.991840       140.735080      -99.038410
01082023_BrnoKrios_Arctis_WebUI_Position_25.tomostar    1802.912497     1524.209408     568.803250      -12.531370      117.092410      -87.699330
```

Since the above command only changes the micrograph name for one tilt series, to change them for all micrographs, you can then use a shell script in the warp_tiltseries directory to process the tilt series one by one,
```
for dir in *.xml; do
    if [ -f "$dir"  ]; then
        base=`basename $dir .xml`
        echo $base
        cd ../26s
        sh con.sh $base 26s
        dsdsh convert_pytom $base\_26s.star $base
        cd -
    fi
done
```
Since the information for tilt series are stored as ```$mic.xml``` in WARP, the above script loops through the xml files for all tilt series in the ```warp_tiltseries``` directory, and processes all the template matching results which are stored in ```../26s``` with name ```$base_26s.star```. Since pyTOM and OPUS-ET reside in different environment, you can execute ```sh con.sh $base 26s``` in the first pass with pyTOM activated, then switch to ```dsdsh convert_pytom $base\_26s.star $base``` in the second pass with OPUS-ET activated. 

When the template matching results for each tilt series are converted into WARP-compatible format and stored as ```$base_norm.star``` with a ```_norm.star``` suffix, you are ready to export subtomograms!

***OPUS-ET supports MRC files in both 32-bit and 16-bit floating point formats***. If you want WARP to export MRC files specifically in 32-bit float, set:
```
export WARP_FORCE_MRC_FLOAT32=1
``` 

In addition, you need to update your LD_LIBRARY_PATH so that it includes the paths to the modified WARP binaries and its conda environment:
```
export LD_LIBRARY_PATH=/work/home/alncat/.conda/envs/warp_build/lib/:$LD_LIBRARY_PATH
export LD_LIBRARY_PATH=/work/home/alncat/test/warp/Release/linux-x64/publish/:$LD_LIBRARY_PATH
```
Here we assume:
* the modified WARP is installed in /work/home/alncat/test/warp/, and
* the conda environment used to build/run the modified WARP is named warp_build.

You can then export the template matching results using the following command
```
~/test/warp/Release/linux-x64/WarpTools ts_export_particles --settings warp_tiltseries.settings --input_directory 26s/ --input_pattern "*_norm.star" \
--output_star warp_tiltseries/matching26s.star --output_angpix 3.37 --box 128 --diameter 440 --relative_output_paths \
--3d --coords_angpix 3.37 --output_ctf_csv --dont_correct_ctf_3d 
```
Replace the path ```~/test/warp/Release/linux-x64/WarpTools``` according to your installation path, and specify ```--input_directory```, ```--input_pattern``` and other settings according to your experimental settings. In this command, we suppose the WARP compitable STAR file ending with ```_norm.star```, i.e., ```--input_pattern "*_norm.star" ```.

**These two options, ```--output_ctf_csv --dont_correct_ctf_3d```, will tell warp to export ctf parameters as csv files, and subtomograms without ctf correction.**

Normalizing 3d volume will tend to increase contrast variation, which might lead to excessively large variations, especially for memberane bound proteins.
We may also consider exporting particles without normalizing 3d volume, which can be done by including an argument ```--dont_normalize_3d```. 

The picked subtomograms and their corresponding CTF parameter files exported by WARP are stored in the warp_tiltseries/subtomo directory. At the same time, WARP also writes out a STAR file that contains the subtomogram coordinates and paths, the paths to their CTF files, and their orientations, e.g.,
```
data_

loop_
_rlnCoordinateX #1
_rlnCoordinateY #2
_rlnCoordinateZ #3
_rlnAngleRot #4
_rlnAngleTilt #5
_rlnAnglePsi #6
_rlnMicrographName #7
_rlnMagnification #8
_rlnDetectorPixelSize #9
_rlnCtfMaxResolution #10
_rlnImageName #11
_rlnCtfImage #12
_rlnPixelSize #13
_rlnVoltage #14
_rlnSphericalAberration #15
  3024.000  2612.000  1124.000  -116.6158  115.0384   176.6427  TS_026.tomostar  10000.0  3.37000  7.0  subtomo/TS_026/TS_026_0000000_3.37A.mrc  subtomo/TS_026/TS_026_0000000_ctf_3.37A.mrc  3.37000  300.000  2.700
  2424.000  2760.000   744.000     0.1958   94.1993   -77.6708  TS_026.tomostar  10000.0  3.37000  7.0  subtomo/TS_026/TS_026_0000001_3.37A.mrc  subtomo/TS_026/TS_026_0000001_ctf_3.37A.mrc  3.37000  300.000  2.700
  1076.000   452.000  1292.000  -147.3977  136.6419    -6.4474  TS_026.tomostar  10000.0  3.37000  7.0  subtomo/TS_026/TS_026_0000002_3.37A.mrc  subtomo/TS_026/TS_026_0000002_ctf_3.37A.mrc  3.37000  300.000  2.700
   312.000  3296.000   960.000     2.6629   87.6358    77.3122  TS_026.tomostar  10000.0  3.37000  7.0  subtomo/TS_026/TS_026_0000003_3.37A.mrc  subtomo/TS_026/TS_026_0000003_ctf_3.37A.mrc  3.37000  300.000  2.700
   380.000  1176.000   916.000   148.8487   90.8356   -50.9992  TS_026.tomostar  10000.0  3.37000  7.0  subtomo/TS_026/TS_026_0000004_3.37A.mrc  subtomo/TS_026/TS_026_0000004_ctf_3.37A.mrc  3.37000  300.000  2.700
  2716.000  1440.000  1180.000   173.0026  104.7157   -85.6754  TS_026.tomostar  10000.0  3.37000  7.0  subtomo/TS_026/TS_026_0000005_3.37A.mrc  subtomo/TS_026/TS_026_0000005_ctf_3.37A.mrc  3.37000  300.000  2.700
``` 

The command above will generate a STAR file named ```matching26s.star``` in the ```warp_tiltseries``` directory.

Here, we compare the CTF and subtomogram reconstructed by WARP with and without ```--dont_correct_ctf_3d```.

CTF with ```--dont_correct_ctf_3d``` show fluctuations like conventional 2D CTF

<img width="233" height="182" alt="image" src="https://github.com/user-attachments/assets/dca051b1-1165-420c-a23f-c99ccf9de726" />

CTF without ```--dont_correct_ctf_3d``` is positive, which equals to ```CTF*CTFunweighted/|CTFunweighted|```

<img width="185" height="181" alt="image" src="https://github.com/user-attachments/assets/b534726a-fcc5-4afa-91d9-bb859f854e4a" />

Subtomogram with ```--dont_correct_ctf_3d```

<img width="180" height="180" alt="image" src="https://github.com/user-attachments/assets/cb18576a-ace7-43c8-acea-4bcf95e73c60" />

Subtomogram without ```--dont_correct_ctf_3d``` equals to ```img*CTF/|CTFunweighted|```

<img width="180" height="181" alt="image" src="https://github.com/user-attachments/assets/af8990d1-fd97-4a2d-a75c-854f062c01fd" />

At this step, you have all the required input files for training OPUS-ET in the ```warp_tiltseries``` folder: 

```
matching26s.star #starfile with information for all subtomograms
subtomo/ #folder storing subtomgrams and per-particle 3DCTF parameters stored in mrc and csv
    TS_026
        TS_026_0000000_3.37A.mrc
        TS_026_0000000_ctf_3.37A.csv
        TS_026_0000000_ctf_3.37A.mrc
        TS_026_0000001_3.37A.mrc
        TS_026_0000001_ctf_3.37A.csv
```

## Subtomogram Averaging in pyTOM/Relion (Optional)
This step is optional and can be safely skipped.
Before filtering the template matching results, you may perform subtomogram averaging in PyTOM to further refine the local rotations and translations of subtomograms with respect to the template. However, the OPUS-ET framework is sufficiently robust to pose inaccuracies, so you can also work directly with the raw template matching (TM) results without this additional averaging step.

If you want to perform STA in PyTOM, you first need to convert the matching26s.star file to XML format:
```
convert.py -f matching26s.star -o xml
```
This will generate an XML particle list that PyTOM can use for subtomogram averaging. You can then perform STA in PyTOM using this XML file together with a spherical mask that encloses the molecule of interest, using the command
```
mpiexec -n 21 GLocalJob.py --particleList matching26s.xml --mask ../26s/mask_ref.mrc --numberIterations 1 --pixelSize 3.37 --particleDiameter 480 --binning 1 --destination Refine3D/26stm/ --angleShells 3 --angleIncrement 3.00 --jobName Refine3D/26stm/glocal_input_params_align.xml --reference ../26s/ref26s.mrc --gpuID 0,1,2,3
```

After STA, you should convert the xml file back to starfile using
```
convert.py -f 0-ParticleList.xml -o star --rln-voltage 300 --rln-spherical-aberration 2.7 --pixelSize 3.37
```
The ```0-ParticleList.star``` can then be used for training OPUS-ET.

You can also use Relion 3.0.8 to perform STA! Relion can perform global orientation and translation search. The command for STA in Relion is
```
mpirun -n 17  --oversubscribe  --bind-to none --mca btl '^openib' relion_refine_mpi --o ../Refine3D/atp_refine/run --auto_refine --split_random_halves --i ../optomo/zatpf/particles.star --ref ../Refine3D/atp_more/0-AllFiltered.mrc --ini_high 10 --dont_combine_weights_via_disc --pool 3 --pad 2  --ctf --particle_diameter 380 --flatten_solvent --zero_mask --oversampling 1 --healpix_order 2 --auto_local_healpix_order 4 --offset_range 6 --offset_step 2 --sym C1 --low_resol_join_halves 35 --norm --scale  --j 4 --firstiter_cc --free_gpu_memory 256 --gpu 0,1,2,3 --adaptive_fraction 0.95 --solvent_mask ../optomo/zatprefm/mask.mrc --skip_gridding
```
where ```--solvent_mask``` specifies a mask enclosing the template, which can be created by following WARP's tutorial.

# Prepare Input Files

There is only **one step** required to prepare the input files for OPUS-ET. You only need to convert the pose parameters in the STAR file generated by WARP into a pickle file. This can be done with:
```
dsdsh prepare matching26s.star 3.37 128
```
Here, the arguments after dsdsh prepare are, respectively:
1. the STAR filename (matching26s.star),
2. the pixel size in Ångström (3.37),
3. the subtomogram box size (128, for 128×128×128 volumes in this example).

Or equivalently, via, 
```
dsd parse_pose_star matching26s.star -D 128 --Apix 3.37 -o matching26s_pose_euler.pkl
```

This command will produce a file named ```matching26s_pose_euler.pkl```, which stores the pose parameters of all subtomograms.

For macromolecules with certain symmetries, we recommend to expand the starfile using the corresponding symmetries before training, which is 
equivalent to augment the candidate rotation angles for each subtomogram. Then, the subtomograms with the correct symmetry will be mapped to the same region in the latent space during training.
The symmetry expansion can be preformed by using **Relion**, e.g.,
```
relion_particle_symmetry_expand --i matching26s.star --sym C2
```
The default output starfile is named as ```expanded.star```. You can then create a pickle file using ```expanded.star```.

Next, we need to create a mask for training (conceptually similar to mask creation in WARP/M, but here we typically use a softer mask). In most cases, a simple spherical mask generated with PyTOM is sufficient:
```
create_mask.py -o mask.mrc -b 128 -r 46 -s 2
```
where ```-o``` specifies the name of mask, ```-b``` specifies the size of mask, ```-r``` specifies the radius of sphere, and ```-s``` specifies the deviation of sphere.
For more complex cases, you can create a mask directly from an STA average using relion_mask_create. After selecting a suitable contour level that encloses the molecule of interest, you can run, for example:
```
relion_mask_create --i average-FinalFiltered_24.96.mrc --o mask.mrc --ini_threshold 3.64 --extend_inimask 2 --width_soft_edge 6 --lowpass 30
```
This produces a soft-edged mask based on the STA map. However, for the purpose of filtering template matching results, a simple spherical mask is usually sufficient and often preferred.

# Train OPUS-ET
With all these files ready, we can start training OPUS-ET!
```
matching26s.star #starfile with metadata for subtomograms
matching26s_pose_euler.pkl #pickle file with pose information for subtomograms
subtomo #directory with subtomograms and CTF parameters in csv format
mask.mrc #soft mask enclosing molecule of interest
```
The training is performed by calling
```
dsd train_tomo matching26s.star --poses matching26s_pose_euler.pkl -n 50 -b 8 --zdim 12 --lr 6e-5 --num-gpus 4 --multigpu --beta-control 0.5 \
 -o . -r mask.mrc --split deep_splt.pkl --lamb 0.6 --bfactor 3.5 --valfrac 0.1 --templateres 144 --tmp-prefix tmp \
--datadir /work/jpma/luo/tomo/warp_DEF/metadata/warp_tiltseries/ --angpix 3.37 --downfrac 1. --estpose --plot \
--warp --tilt-step 2 --tilt-range 50 --ctfalpha 0. --ctfbeta 1.
```
In the above command, the important parameters are ```--poses```, ```--datadir```, ```--angpix```, ```num-gpus```, ```--tilt-step```, ```--tilt-range```, ```--ctfalpha```, and ```--ctfbeta```, 

```poses``` specifies the pose pickle file we have prepared. 

```datadir``` specifies the root directory of ```subtomo```. 

```angpix``` specifies the angstrom per pixel value of the subtomogram. 

```num-gpus``` specifies the number of GPUs utlilized by OPUS-ET. If you have a cluster with 4 gpus, you can set it to be 4.

```--tilt-range``` specifies the range of tilt angles, which is from ```-50``` to ```50``` in this case, 

and ```--tilt-step``` specifies the interval between successive tilt angles, which is ```2``` in this case, 

and ```--warp``` will enable ```io``` in WARP style. 

```--ctfalpha``` controls the level of ctf correction applied to subtomogram, and ```--ctfbeta``` controls the power of ctf correction applied to reconstruction from OPUS-ET. In most cases, you can simply use ```--ctfalpha 0 --ctfbeta 1```, which corresponds to training on phase-flipped subtomograms with full CTF correction applied on the OPUS-ET reconstruction. 

```--templateres``` is also an important parameter worth noting. It controls the size of reconstruction output by neural network. You can set it according to the size of subtomogram. We usually keep ```(subtomogram_size*mask_frac)/templateres``` around 0.75, ```subtomogram_size``` is the size of subtomogram, ```mask_frac``` is the ratio between the largest diameter of mask and the size of subtomogram.

Increasing ```--ctfbeta``` will amplify intensity variations in the reconstructed volume, which can be problematic if the overall intensity range becomes excessively large. If the intensity distribution in your dataset varies strongly between particles, we recommend setting ```--ctfalpha 0.5 --ctfbeta 0.5```, namely, lowering ```ctfbeta``` to increase the ctfvalue, and multiplying ctf to lower the contrast of input. For example, this configuration works well on the ATP synthase dataset from EMPIAR-11830 (C. reinhardtii), where some particles exhibit intensities that are tens of times stronger than others. 

Ommiting ```--estpose``` if pose parameter estimation leads to nan during training.

More conveniently and efficiently, we can train OPUS-ET using ```torchrun```,
```
torchrun --nproc_per_node=4 -m cryodrgn.commands.train_tomo_dist ../zribotmt/ribotm.star --poses ../zribotmt/ribotm_pose_euler.pkl \
-n 40 -b 12 --zdim 12 --lr 4.5e-5 --num-gpus 4 --multigpu --beta-control 0.5 -o . -r ../zribotmt/mask.mrc --split deep.pkl \
--lamb 0.5 --bfactor 3.75 --valfrac 0.1 --templateres 128 --tmp-prefix tmp --datadir /work/jpma/luo/tomo/warp_DEF/metadata/warp_tiltseries/ \
 --angpix 3.37 --downfrac 1. --warp --tilt-range 50 --tilt-step 2 --ctfalpha 0. --ctfbeta 1. --estpose
```
where ```cryodrgn.commands.train_tomo_dist``` is the distributed data parallel training script. Note that ```--multipgu``` and ```--num-gpus``` arguments are useless here. We recommend to **omit** ```--plot``` in the training command, which will slow down the training process. The training script binds 1 training process to 1 gpu according to its local rank.

If you have horovod installed, you can train OPUS-ET using following commands.
Firstly,
```
module load openmpi
```
Then,
```
horovodrun -np 4 dsd train_tomo_hvd matching26s.star --poses matching26s_pose_euler.pkl -n 50 -b 8 --zdim 12 --lr 6e-5 --num-gpus 1 --multigpu --beta-control 0.5 \
 -o . -r mask.mrc --split deep_splt.pkl --lamb 0.6 --bfactor 3.5 --valfrac 0.1 --templateres 176 --tmp-prefix tmp \
--datadir /work/jpma/luo/tomo/warp_DEF/metadata/warp_tiltseries/ --angpix 3.37 --downfrac 1. --estpose --plot \
--warp --tilt-step 2 --tilt-range 50 --ctfalpha 0. --ctfbeta 1.
```
Note that, we changed num-gpus to 1 since each process now only occupies 1 gpu. This version is faster than the default ```dsd train_tomo```.


To resume training from a checkpoint, using
```
dsd train_tomo matching26s.star --poses matching26s_pose_euler.pkl -n 50 -b 8 --zdim 12 --lr 6e-5 --num-gpus 4 --multigpu --beta-control 0.5 -o . -r mask.mrc --split deep_splt.pkl --lamb 0.6 --bfactor 3.5 --valfrac 0.1 --templateres 176 --tmp-prefix tmp --datadir /work/jpma/luo/tomo/warp_DEF/metadata/warp_tiltseries/ --angpix 3.37 --downfrac 1. --estpose --plot --warp --tilt-step 2 --tilt-range 50 --load weights.19.pkl --latents z.19.pkl --ctfalpha 0. --ctfbeta 1.
```
,
```
horovodrun -np 4 dsd train_tomo_hvd matching26s.star --poses matching26s_pose_euler.pkl -n 50 -b 8 --zdim 12 --lr 6e-5 --num-gpus 1 --multigpu --beta-control 0.5 -o . -r mask.mrc --split deep_splt.pkl --lamb 0.6 --bfactor 3.5 --valfrac 0.1 --templateres 176 --tmp-prefix tmp --datadir /work/jpma/luo/tomo/warp_DEF/metadata/warp_tiltseries/ --angpix 3.37 --downfrac 1. --estpose --plot --warp --tilt-step 2 --tilt-range 50 --load weights.19.pkl --latents z.19.pkl --ctfalpha 0. --ctfbeta 1.
```
or

```
torchrun --nproc_per_node=4 -m cryodrgn.commands.train_tomo_dist ../zribotmt/ribotm.star --poses ../zribotmt/ribotm_pose_euler.pkl -n 40 -b 12 --zdim 12 --lr 4.5e-5 --num-gpus 4 --multigpu --beta-control 0.5 -o . -r ../zribotmt/mask.mrc --split deep.pkl --lamb 0.5 --bfactor 3.75 --valfrac 0.1 --templateres 128 --tmp-prefix tmp --datadir /work/jpma/luo/tomo/warp_DEF/metadata/warp_tiltseries/ --angpix 3.37 --downfrac 1. --warp --tilt-range 50 --tilt-step 2 --ctfalpha 0. --ctfbeta 1. --estpose --load weights.19.pkl --latents z.19.pkl
```
Namely, using ```--load weights.N.pkl``` to load the saved weights, and ```--latents z.N.pkl``` to load the saved latent codes.
 
# Result Analysis
After training, we can analyze results as following.
Check the Readme file for detailed analysis commands. Change to the directory storing training results.
We can first perform a KMean and PC analysis for the learned latent space at training epoch 39 using
```
dsdsh analyze . 39 10 20
```
The above command clustered the latent space into 20 classes and 12 principal components.
The analysis result is in ```analyze.39```, the kmeans clustering is in ```analyze.29/kmeans20```.
Check these folders for UMAP visualizations.
You can reconstruct the structure at the KMeans cluster centers using
```
dsdsh eval_vol . 39 kmeans 20 3.37
```
The reconstructed volumes are in ```analyze.29/kmeans20/```. You can then inspect them to figure out 
the 3D structure of each cluster.

To reconstruct volumes along a principal components, you can execute
```
dsdsh eval_vol . 39 pc 9 3.37
```
The reconstructed volumes are in ```analyze.39/pc9/```.
The above command create 10 volumes along PC9. You can visualize them as movie using ```vseries``` command in ChimeraX.
OPUS-ET implements a more complex focused analysis method, which allows you to perform a second round of filtering by focusing on
selected clusters from the first round of clustering. Check out Readme file for more details!

For example, for a dataset with a large number of subtomograms, 20 classes is often too coarse,
<img width="640" height="480" alt="image" src="https://github.com/user-attachments/assets/67a12d40-bdc8-4e72-bc25-55c74103ea2e" />

The class 6 and class 8 in the first round of clustering might be hard to separate, you can perform a second round of clustering focusing 
on them, resulting in,
<img width="640" height="480" alt="image" src="https://github.com/user-attachments/assets/10ddf552-b20d-4306-b914-8e2356d7a428" />

The separation between classes 0-5, class 14 and other classes then becomes clearer.

### Retrieving subtomograms
To get the subtomograms in each cluster, you can extract the STAR file for each cluster using
```
dsdsh parse_pose matching26s.star 128 3.37 . 39 20
```
or equivalently, via,
```
dsd parse_pose_star matching26s.star -D 128 --Apix 3.37 --labels analyze.39/kmeans20/labels.pkl --outdir analyze.39/kmeans20/
```
You can then find the starfile for each cluster in ```analyze.29/kmeans20``` with the name ```pre*.star```. Usually we need to join classes with similar maps to form a bigger cluster.
The classes can be joined using ```combine_star``` command in OPUS-ET and exported to other software such as pyTOM and WARP/M for further refinements!

For example, you can use
```
dsdsh combine_star analyze.29/kmeans20/pre2.star analyze.29/kmeans20/pre3.star union.star
```
to combine class 2 and class 3 and get a ```union.star```. Combing other classes into ```union.star``` using
```
dsdsh combine_star union.star analyze.29/kmeans20/pre4.star union.star
```

# High resolution refinement in WARP/M
With the subtomograms belong to target specie are identified, you can start refining them using M!
You can directly import the starfile of selected clusters into M for further refinement, i.e., using ```create_species``` in M!
Before importing the cluster, you should split the starfile into two halves, and reconstruct the maps for them.

You can perform the conversion using
```
dsdsh convert_star union.star 3.37
```
where the last argument is the angstrom per pixel value of the tilt series. Then reconstructing the map for each subset ```1 or 2``` using the command inside the ```warp_tiltseries``` folder,
```
mpirun -np 24 relion_reconstruct_mpi --i ../optomo/z26s/union.star --o maps/atp1.mrc --ctf --skip_gridding --3d_rot --subset 1
```

You can also use **pyTOM** to obtain subtomogram averages, e.g., 
first of all, split the starfile according to subset, resulting in two starfiles for independent subsets,
```
import starfile
import pandas as pd
import numpy as np
import os
import sys

file_name = sys.argv[1]
df = starfile.read(file_name + '.star')
#df = df.groupby('rlnImageName').first().reset_index() #for removing symmetry expansion
df['rlnRandomSubset'] = df.index % 2 + 1 #even odd split

print(f'write out {len(df)} particles to {file_name}30')
starfile.write(df[df['rlnRandomSubset'] == 1], file_name+'1.star')
starfile.write(df[df['rlnRandomSubset'] == 2], file_name+'2.star')
starfile.write(df, file_name+'all.star')
sys.exit(0)
```
Note that there is a line ```df = df.groupby('rlnImageName').first().reset_index() #for removing symmetry expansion```
in the above script. This line should be enabled if your starfile have been expanded according to symmetry, and you
would like to get the particle set before expansion. Enabling it will keep
only one of the expanded copies in the starfiles.
 
and convert them to xml files
```
convert.py -f union1.star --o xml
```
Second, using ```average.py``` in pyTOM to perform subtomogram averaging,
```
average.py -p union1.xml -a maps/atp1.mrc -g 0 -c 1 -s
```
Lastly, correct the angpix in header using **IMOD** since **pyTOM outputs mrc with angpix 1**,
```
alterheader maps/atp1.mrc -d 3.37,3.37,3.37
```
where ```3.37``` is the angpix of the subtomogram used in reconstruction.
You can also use OPUS-ET to generate a subtomogram average via the encode-mode ```fixed```,
First, prepare the pickle file for training,
```
dsd parse_pose_star union1.star -o union1_pose_euler.pkl -D 128 --Apix 3.37
```
Next, training with a fixed latent code for all images, i.e., training a decoder to represent 3d volume,
```
torchrun --nproc_per_node=4 -m cryodrgn.commands.train_tomo_dist union1.star --poses union1_pose_euler.pkl -n 20 -b 12 --zdim 12 --lr 4.e-5 --num-gpus 4 --multigpu --beta-control 0.5 -o . -r ../zribo_test/mask.mrc --split deep_splt.pkl --lamb 0.5 --bfactor 4. --valfrac 0.1 --templateres 160 --tmp-prefix tmp --datadir /work/jpma/luo/tomo/warp_DEF/metadata/warp_tiltseries/ --angpix 3.37 --downfrac 1. --warp --ctfalpha 0 --ctfbeta 1 --encode-mode fixed --checkpoint 10
```
Note that ```--encode-mode``` is set to be ```fixed``` in the above command. You should set ```--tilt-range``` and ```--tilt-step``` according to your data settings.

Finally, you can use the ```tmp0.mrc``` inside your training directory as the consensus model.
Similary, you can train OPUS-ET to get subtomgram average for the other half.

Using the command below to create a specie in M, 
```
~/test/warp/Release/linux-x64/MTools create_species --population m/riboori.population --name atpc2 --diameter 320 --sym C2 --temporal_samples 1 --half1 warp_tiltseries/maps/atp1.mrc --half2 warp_tiltseries/maps/atp2.mrc --mask warp_tiltseries/maps/atpmask.mrc --particles_relion optomo/z26s/union.star --angpix_resample 1.96 --lowpass 15
```
After creating the species, you can perform refinement in M.
We can use the following command to perform pose and ctf refinement,
```
nohup ~/test/warp/Release/linux-x64/publish/MCore --population m/riboori.population --refine_imagewarp 4x4 --refine_particles --ctf_defocus --perdevice_refine 1 >logr 2> err&
```
You can experiment with more refinement settings according to WARP's tutorial.
After obtaining a high-resolution consensus reconstruction, you can reimport the ```xx_particles.star``` from M into WARP (containing the refined poses!), which is in the species folder. 
You can convert the starfile in WARP/M's format to relion's format before reimporting.
```
dsdsh convert_warp atp_particles.star 1.96
```
You should set the correct value for ```angpix``` (last argument) in the above script since the starfile from WARP/M uses coordinate in absolute unit, angpix. Moreover, you can specify the voltage and spherical aberration via ```--kv 300 --cs 2.7```, respectively.

After conversion, you can directly import the ```***_relion.star``` file in the species folder into WARP to reconstruct subtomograms. 
For example, suppose the specie is in ```m/species/26s_b8555e5d```, the following command can export subtomograms,
```
~/test/warp/Release/linux-x64/WarpTools ts_export_particles --settings warp_tiltseries.settings --input_directory m/species/26s_b8555e5d/ --input_pattern "*_relion.star" \
--output_star warp_tiltseries/matching_26sr.star --output_angpix 2.72 --box 160 --diameter 360 --relative_output_paths \
--3d --coords_angpix 1.96 --output_ctf_csv --dont_correct_ctf_3d
```

The output star is located in ```warp_tiltseries/matching_26sr.star```.

You can then redo the whole process with refined subtomograms to analyze the structural heterogeneity of the refined specie. In this case, you can create a mask using the subtomogram average to focus on densities around the subtomogram average during structural heterogeneity analysis. You can even uncover multibody dynamics by creating mutlibody segmentation and preparing input files according to the tutorial in 
https://github.com/alncat/opusDSD/wiki/Multi%E2%80%90body-structural-disentanglement-in-OPUS%E2%80%90DSD2 .
OPUS-ET can be trained on newly reconstructed subtomograms, and uncovering structural dynamics of molecule of interest in high-resolution!

# Resolving Structural Heterogeniety Using M's Refinement Results

## Mask creation using subtomogram average
You can create a mask using the subtomogram average generated by M for training OPUS-ET. First, you should make the subtomogram average
to be the same size as the subtomgram exported by WARP. This can be done by using Relion's routines to resample and crop the subtomogram average. Suppose the subtomogram average with name ```atp_filt.mrc``` in ```m/species/atp_xxx``` is of size 326 and pixel spacing 1.96 Å, and the exported subtomograms are of size 180 and pixel spacing 2.72, we can resample the subtomogram average using commands
```
relion_image_handler --i atp_filt.mrc --o atp_tmp.mrc --rescale_angpix 2.72
relion_image_handler --i atp_tmp.mrc --o atp_mask.mrc --new_box 180
```
The resulting ```atp_mask.mrc``` is then of size 180 and pixel spacing 2.72, and can be used for mask creation.
Lastly, using the command
```
relion_mask_create --i atp_mask.mrc --o mask.mrc --ini_threshold 0.01 --extend_inimask 2 --width_soft_edge 8 --j 8
```
to create a mask. You should adjust the ```--ini_threshold 0.01 --extend_inimask 2 --width_soft_edge 8``` according to your maps.

## Prepare input files for training OPUS-ET with multibody dynamics
To prepare input files for training OPUS-ET with multibody dynamics, you should first segment the subtomogram average into different rigid bodies using ChimeraX. A tutorial can be found in https://github.com/alncat/opusDSD/wiki/Multi%E2%80%90body-structural-disentanglement-in-OPUS%E2%80%90DSD2.

<img width="444.5" height="326" alt="image" src="https://github.com/user-attachments/assets/6c9016f0-6709-4c13-80a6-25a49c7699d1" />

Next, you can create masks for different rigid bodies for defining their shape statitistics, i.e., center of mass and principal axes. Hence, in this step, we create masks without any smoothing using
```
relion_mask_create --i atp_mask.mrc --o mask.mrc --ini_threshold 0.02 --j 8
```

<img width="444.5" height="326" alt="image" src="https://github.com/user-attachments/assets/4cd8db58-b8bd-415c-9126-0cdde335f5e1" />

Then, you can create a STAR file, named as ```2-bodies.star```, to define the relative movement between two bodies,
```
data_
loop_
_rlnBodyMaskName
_rlnBodyRotateRelativeTo
_rlnBodySigmaAngles
_rlnBodySigmaOffset
_rlnBodyReferenceName
Masks/mask1h.mrc 2 10 2 Masks/lefth.mrc
Masks/mask2h.mrc 1 10 2 Masks/righth.mrc
```
The above configuration specifies that the left rigid body is moving in relative to the center of mass of the right rigid body, and 
the right rigid body is moving in relative to the center of mass of the left rigid body. The parameters, ```rlnBodySigmaOffset``` and ```rlnBodySigmaOffset```, are not used by OPUS-ET. Hence, you can use default values.

The input file for training OPUS-ET with multibody dynamics can then be prepared using,
```
dsdsh prepare_multi atp.star 180 2.72 2-bodies.star 2 --outmasks atp2bodies
```
The metadata defining the rigid bodies are stored in ```atp2bodies.pkl```. 

The command for training OPUS-ET with rigid-body dynamics is:
```
dsd train_tomo matpfull_expanded.star --poses matpfull_expanded_pose_euler.pkl -n 50 -b 8 --zdim 12 --lr 3.5e-5 --num-gpus 4 --multigpu --beta-control 0.6 -o . -r ../zatpmulti5/atpmask.mrc --split deep_splt.pkl --lamb 0.3 --bfactor 10. --valfrac 0.1 --templateres 192 --tmp-prefix tmp --datadir /work/jpma/luo/tomo/visual_pro/metadata/warp_tiltseries/ --angpix 2.72 --downfrac 1. --plot --warp --tilt-range 69 --tilt-step 3 --estpose --ctfalpha 0.5 --ctfbeta 0.5 --masks ../atp2bodies.pkl
```
or
```
torchrun --nproc_per_node=4 -m cryodrgn.commands.train_tomo_dist -m matpfull_expanded.star --poses matpfull_expanded_pose_euler.pkl -n 50 -b 8 --zdim 12 --lr 3.5e-5 --num-gpus 4 --multigpu --beta-control 0.6 -o . -r ../zatpmulti5/atpmask.mrc --split deep_splt.pkl --lamb 0.3 --bfactor 10. --valfrac 0.1 --templateres 192 --tmp-prefix tmp --datadir /work/jpma/luo/tomo/visual_pro/metadata/warp_tiltseries/ --angpix 2.72 --downfrac 1. --plot --warp --tilt-range 69 --tilt-step 3 --estpose --ctfalpha 0.5 --ctfbeta 0.5 --masks ../atp2bodies.pkl
```
Namely, you just need to append an argument ```--masks``` to let OPUS-ET load the definition of dynamics model from ```atp2bodies.pkl```, and train with multi-body dynamics. In this case, we used a relative large bfactor in this case since premultiplying CTF to input subtomogram will lower its
contrast. Hence, we increase the contrast of inputs by bfactor sharpening with large bfactor. 
Normally, we use settings like
```
torchrun --nproc_per_node=4 -m cryodrgn.commands.train_tomo_dist ../zribo_test/matching80s.star --poses ../zribo_test/matching80s_pose_euler.pkl -n 60 -b 8 --zdim 12 --lr 4.e-5 --num-gpus 4 --multigpu --beta-control 0.5 -o . -r ../zribo_test/mask.mrc --split deep_splt.pkl --lamb 0.5 --bfactor 4. --valfrac 0.1 --templateres 160 --tmp-prefix tmp --datadir /work/jpma/luo/tomo/warp_DEF/metadata/warp_tiltseries/ --angpix 3.37 --downfrac 1. --estpose --plot --warp --ctfalpha 0 --ctfbeta 1 --masks ../mask_params.pkl
```

## Result analysis
After training with multi-body dynamics, there are an additonal conformation latent space to be explored. We can use PCA in conformation latent space to reconstruct multi-body movements. For example,

```
dsdsh eval_vol . 15 dpc 1 2.72 --kmeans 20 --dfk 5 --masks ../atp2bodies.pkl
```
in the above command, ```dpc``` specifies the PC to be traversed are in conformation latent space,
```--kmeans 20 --dfk 5``` selects the class 5 in the 20 KMeans clusters in composition latent space as template,
```--masks ../atp2bodies.pkl``` specifies the location of pickled definition of dynamics model used in training. The above 
command will create a trajectory along PC1 in conformation latent space using the class 5 in the 20 KMeans clusters in composition latent space as template.



The expected filtering result is shown below:

<img width="555" height="636" alt="image" src="https://github.com/user-attachments/assets/883a6466-93c6-436a-889e-0cdad8b86965" />

The histograms shows that OPUS-ET can retrieve subtomograms from Template Matching result that overlap with the ground-truth results from DeePiCt. OPUS-ET overlapping with DeePict
refers to the number of subtomograms in classes 12-17 that overlaps with DeePiCt's result, similarly for tomoDRGN. OPUS-ET overlapping ratio refers to the ratio of subtomograms in classes 12-17 that overlaps with DeePiCt's result in each tilt series, similary for tomoDRGN. The template matching results for this case are in the folder https://zenodo.org/records/17627270 with name ```ribotm.star```
