OPUS-TOMO works with WARP which is a great tools for reconstructing subtomograms and estimating per-particle CTFs. 
WARP/M pipeline can generate high-resolution STA results.
# Install Modified WARP
However, our current training procedure works with input subtomograms without CTF correction, and per-particle CTF parameters. Hence, we should modify a small part of 
WARP's code to make it work with OPUS-TOMO!

You can checkout the WARP code in my repository and switch to my branch: alncat, https://github.com/alncat/warp/tree/alncat.
You can then install the WARP from source according to its tutorial.

Normally, we can start training OPUS-TOMO for filtering template matching results, i.e., the subtomograms with their orientations determined. 
Firstly, you should be familiar with WARP for reconstructing tomograms, estimating CTF, and reconstrucing subtomograms.

Suppose you have exported the template matching results using WARP in 3D format using the command

```
~/soft/warp/Release/linux-x64/WarpTools ts_export_particles --settings warp_tiltseries.settings --input_directory 26s/ --input_pattern "*_norm.star" --output_star warp_tiltseries/matching26s.star --output_angpix 3.37 --box 168 --diameter 440 --relative_output_paths --3d --coords_angpix 3.37
```
the picked subtomograms and their corresponding CTF parameter files exported by WARP are then in
the folder ```warp_tiltseries/subtomo```. 
Meanwhile, the WARP will also output a starfile containing the coordinates and paths of subtomograms, the paths of their CTFs, and their orientations. The above command 
will generate such a starfile named ```matching26s.star``` in ```warp_tiltseries``` folder.

You then have all the required input files for training OPUS-TOMO. 
```
matching26s.star #starfile with information for all subtomograms
subtomo/ #folder storing subtomgrams and per-particle 3DCTF parameters
```

# Prepare Input Files

The training is similar as filtering template matching results.
