This tutorial show you how to convert ***desktop M***'s 2D particle image series to subtomograms for training OPUS-ET!

The dataset used in this tutorial is the high resolution subtomogram averaging (STA) result from EMPIAR 11843 https://www.ebi.ac.uk/empiar/EMPIAR-11843/ . You can download the second dataset (Image tilt-series subtomograms of ribosomes extracted from EMPIAR-10499 at intramolecular scale, medium box, small pixel) from the server. You should also download the starfile for this dataset from https://ftp.ebi.ac.uk/empiar/world_availability/11843/data/starfiles/, which is named as 10499_22k_box210_angpix1.7.star .

## Data Preparation

The input image tilt series are assumed to have ***the same number of tilts*** for each subtomogram. In this case, the tilt range is between -60 and 60, with a step of size 3. More importantly, ***the image from tilt angle 0 should be numbered as the first image in the series!***
If you have other settings, you can open an issue and we will try to work it out!

The input image tilt series can be converted to formats for OPUS-ET simply by running

```
dsd prepare_subtomos 10499_22k_box210_angpix1.7.star --datadir /work/jpma/luo/tomo/10499/ --angpix 1.7 -o opus/ \
--tilt-step 3 --tilt-range 60
```
The ```--datadir``` refers the directory storing the image tilt series dataset, while ```--angpix``` refers the angstrom per pixel, ```-o``` then specifies an output directory (which is dummy), and ```--tilt-step 3 --tilt-range 60``` specify the step and range of tilt angles. With ```--tilt-step 3 --tilt-range 60```, the command will write defocus for (60*2)/3+1, i.e., 41 tilts into ctf starfile. If the number of tilts for a subtomogram is less than 41, the scale parameters for the tilts without defocus values will be set to zero.

This command will create a new folder ```subtomos``` under the directory that you issue this command, which is ```10499_22k_box210_angpix1.7.star``` in this case.
The starfile containing metadata for all subtomos will be stored in the ```subtomos/subtomos.star```. Each subtomogram will also has its own starfile ```xxxx_subtomo.star``` and ```xxxx_ctf.star```, which contain the tilt angles and the ctf data for each tilt of the subtomogram, respectively.

The subtomograms can then be reconstructed by running the ```reconstruct_subtomo.py``` script in the repositary of OPUS-ET ( https://github.com/alncat/opusTomo/blob/main/reconstruct_subtomo.py). This script will use the relion_reconstruct command from ```RELION/3.0.8``` to reconstruct subtomogram, make sure the command is accessible.
```
python /path/to/reconstruct_subtomo.py
```
Make sure that this command is executed in the parent folder of ```subtomos```, and the image series in ```xxxx_subtomo.star``` is accessible according to the path in the starfile from your execution folder (if it is a relative path).

After the subtomograms are reconstructed, you can prepare the pose pickle file by
```
dsdsh prepare subtomos.star 210 1.7
```
Then, you can create a spherical mask for this case. If you have ```pytom``` installed, the mask can be created by
```
create_mask.py -o mask.mrc -b 210 -r 88 -s 1
```
where ```b``` specifies the size of box, ```r``` specifies the radius of mask.
We can now check if all required input files are ready:
```
subtomos.star #starfile for all subtomograms and their ctfs
subtomos_pose_euler.pkl #pose pickle file
mask.mrc #a mask specifying region of interest (ROI)
***_ctf.star in subtomos directory
***.mrc in subtomos directory
```
## Training

Next, OPUS-ET can be trained by
```
dsd train_tomo subtomos.star --poses subtomos_pose_euler.pkl -n 40 -b 8 --zdim 12 --lr 7e-5 --num-gpus 4 --multigpu --beta-control 1. -o . -r mask.mrc --split ribo_split.pkl --lamb 0.4 --bfactor 2. --valfrac 0.1 --templateres 192 --datadir /work/jpma/luo/tomo/10499/opus/subtomos/ --angpix 1.7 --downfrac 0.85 --estpose --plot
```
where ```--datadir``` specifies the root directory of subtomograms, ```--angpix``` specifies the angstrom per pixel of the subtomogram, and ```--estpose``` toggles on the network to estimate pose parameters, you can omit it if it doesn't work well.
By default, the gradient is accumulated every two iterations, so the effective batch size will be 8(b)*4(num-gpus)*2(accum-step) in this case.
With horovod installed, you can also train OPUS-ET using ```train_tomo_hvd```.
## Results Analysis
After training, the latent space can be visualized and analyzed using similar procedures as in OPUS-DSD.
You can check https://github.com/alncat/opusDSD for reference.
or switch to the template matching result filtering tutorial for reference https://github.com/alncat/opusTomo/wiki/Filtering-Template-Matching-Results.