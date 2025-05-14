WARP is a set of great tools for reconstructing subtomograms and estimating per-particle CTFs. 
Plus, WARP/M pipeline can generate high-resolution STA results by warping the subtomograms. By directly parsing the subtomograms and starfile exported by WARP, OPUS-TOMO works with WARP/M in a seamless way. OPUS-TOMO can replace the labor intensive 3D classification and greatly speed up the tomography workflow by 
producing homogeneous subtomogram set that can achieve high resolution in few shots!

# Install Modified WARP
However, our current training procedure works with input subtomograms without CTF correction, and per-particle CTF parameters. Hence, we should modify a small part of 
WARP's code to make it work with OPUS-TOMO!

You can clone the WARP code in my repository and checkout my branch: alncat, https://github.com/alncat/warp/tree/alncat.
```
git clone https://github.com/alncat/warp
git checkout alncat
```
You can then install the WARP from source according to its tutorial.

# Template Matching using pyTOM and Starfile Conversion
OPUS-TOMO is highly effective on retrieving molecule of interest from noisy template matching results, i.e., the subtomograms with their orientations determined. 
The template matching pipeline using WARP is similar to the process we have described in https://github.com/alncat/opusTomo/wiki/Filtering-Template-Matching-Results-from-PyTOM-and-Further-Refinement-in-WARP-M . 
The difference is only that many parts of the pipeline can be performed by commands in WARPTools!

Firstly, you should be familiar with WARP for reconstructing tomograms by importing alignment parameters from AreTOMO, estimating CTF, and reconstrucing subtomograms.
You can then choose to do template matching using PyTOM and the tomograms reconstructed by WARP (which is ctf corrected!).

Next, you should also be familiar with converting the template matching result from PyTOM to starfiler using PyTOM's ```convert.py```!
You can lookup the process in my template matching tutorial. The conversion is done by the command:
```
convert.py -f 04_Particle_Picking/Picked_Particles/particleList_TM_$1_down.xml --outname $1_down.star --pixelSize 3.37 --binPyTom 4 -o star
``` 
The starfile output by pyTOM often has a blank line between the ```loop_``` and ```_rlnXXX```, you should manually remove it to make the 
starfile be compatible with OPUS-TOMO!

Besides, to make the starfile be compatible with WARP, you should change the ```rlnMicrographName``` field in starfile to WARP/M's convention! WARP/M names tilt series as ```{micrograph_name}.tomostar```. For example, for a given tilt series,``` TS_026```, WARP/M will name it as ```TS_026.tomostar```. Replace all ```rlnMicrographName``` fields to this convention!
This can be completed easily by the following script:
```
import starfile
import pandas as pd
import numpy as np
import os
import sys

file_name = sys.argv[1]
df = starfile.read(file_name + '.star')
mic = sys.argv[2]
df = df[df['rlnMicrographName'].str.contains(mic)]
#change micrograph name
df['rlnMicrographName'] = f"{mic}.tomostar"
coords = ['rlnCoordinateX', 'rlnCoordinateY', 'rlnCoordinateZ']
starfile.write(df[['rlnMicrographName', 'rlnCoordinateX', 'rlnCoordinateY', 'rlnCoordinateZ',
                   'rlnAngleRot', 'rlnAngleTilt', 'rlnAnglePsi',
                   ]], mic+'_norm.star')
sys.exit(0)
```
The above script only change the micrograph name for one tilt series. To change them for all micrographs, store the script as ```rename_mic.py```, you can then use a shell script in the warp_tiltseries directory to process the tilt series one by one,
```
for dir in *.xml; do
    if [ -f "$dir"  ]; then
        base=`basename $dir .xml`
        echo $base
        cd ../26s
        #sh con.sh $base down
        python rename_mic.py $base_down $base
        cd -
    fi
done
```
Since the information for tilt series are stored as ```$mic.xml``` in WARP, the above script loops through the xml files for all tilt series in the ```warp_tiltseries``` directory, and processes all the template matching results which are stored in ```../26s``` with name ```$base_down.star```.

With the template matching results for each tilt series are converted to WARP-compatible format and stored as ```$base_norm.star```, you are ready to export subtomograms!

Currently, OPUS-TOMO only supports mrc file in 32bit, so you should set ```export WARP_FORCE_MRC_FLOAT32=1``` before using WARP.
In addition, you should set the ```LD_LIBRARY_PATH``` to include the path of modified WARP.
```
export LD_LIBRARY_PATH=/work/home/alncat/.conda/envs/warp_build/lib/:$LD_LIBRARY_PATH
export LD_LIBRARY_PATH=/work/home/alncat/test/warp/Release/linux-x64/publish/:$LD_LIBRARY_PATH
```
The above commands assume that the WARP is installed in ```/work/home/alncat/test/```.

You can then export the template matching results using the following command
```
~/soft/warp/Release/linux-x64/WarpTools ts_export_particles --settings warp_tiltseries.settings --input_directory 26s/ --input_pattern "*_norm.star" --output_star warp_tiltseries/matching26s.star --output_angpix 3.37 --box 168 --diameter 440 --relative_output_paths --3d --coords_angpix 3.37
```
Replace the path ```~/soft/warp/Release/linux-x64/WarpTools``` according to your installation path, and specify ```--input_directory```, ```--input_pattern``` and other settings according to your experimental settings.
The picked subtomograms and their corresponding CTF parameter files exported by WARP are then in
the folder ```warp_tiltseries/subtomo```. 
Meanwhile, the WARP will also output a starfile containing the coordinates and paths of subtomograms, the paths of their CTFs, and their orientations. The above command 
will generate such a starfile named ```matching26s.star``` in ```warp_tiltseries``` folder.

You then have all the required input files for training OPUS-TOMO. 

```
matching26s.star #starfile with information for all subtomograms
subtomo/ #folder storing subtomgrams and per-particle 3DCTF parameters
```
## Subtomogram averaging in pyTOM
Before filtering template matching result, you can perform subtomogram averaging in pyTOM! This further determines the 
local rotation and translation of subtomogram w.r.t a template, which significantly reduces the pose errors. 
To perform STA in pyTOM, you needs to convert the ```matching26s.star``` file to xml format using
```
convert.py -f matching26s.star -o xml
```
Then you can perform STA using the xml file, and a spherical mask enclosing the molecule by
```
mpiexec -n 21 GLocalJob.py --particleList matching26s.xml --mask ../26s/mask_ref.mrc --numberIterations 10 --pixelSize 3.37 --particleDiameter 480 --binning 1 --destination Refine3D/26stm/ --angleShells 3 --angleIncrement 3.00 --jobName Refine3D/26stm/glocal_input_params_align.xml --reference ../26s/ref26s.mrc --gpuID 0,1,2,3
```

After STA, you should convert the xml file back to starfile using
```
convert.py -f 9-ParticleList.xml -o star --rln-voltage 300 --rln-spherical-aberration 2.7 --pixelSize 3.37
```
The ```9-ParticleList.star``` can then be used for training OPUS-TOMO.

# Prepare Input Files

There is only one step required to prepare input files! We should convert the pose parameters in the starfile generated by WARP to pickle format. The conversion can be performed by
```
dsdsh prepare matching26s.star 3.37 168
```
The two arguments following the filename of starfile are angpix and the size of subtomogram, respectively.
The above command will generate a new file ```matching26s_pose_euler.pkl```, which stores the pose parameters of subtomograms.

# Train OPUS-TOMO
With all these files ready, we can start training OPUS-TOMO!

