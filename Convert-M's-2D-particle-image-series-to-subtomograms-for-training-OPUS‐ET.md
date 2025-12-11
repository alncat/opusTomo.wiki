This tutorial show you how to convert ***desktop M***'s 2D particle image series to subtomograms for training OPUS-ET!

The dataset used in this tutorial is the high resolution subtomogram averaging (STA) result from EMPIAR 11843 https://www.ebi.ac.uk/empiar/EMPIAR-11843/ . You can download the second dataset (Image tilt-series subtomograms of ribosomes extracted from EMPIAR-10499 at intramolecular scale, medium box, small pixel) from the server. You should also download the starfile for this dataset from https://ftp.ebi.ac.uk/empiar/world_availability/11843/data/starfiles/, which is named as 10499_22k_box210_angpix1.7.star . **For convenience, we have provided a small dataset for testing, which can be downloaded from [10.5281/zenodo.17731598](https://doi.org/10.5281/zenodo.17731598).** You can skip the subtomogram reconstruction and mask creation phase in data preparation when using this dataset.

## Data Preparation
### Subtomogram Reconstruction
The input image tilt series are assumed to have ***the same number of tilts*** for each subtomogram. In this case, the tilt range is between -60 and 60, with a step of size 3. More importantly, ***the image from tilt angle 0 should be numbered as the first image in the series!***
If you have other settings, you can open an issue and we will try to work it out!

The input image tilt series can be converted to formats for OPUS-ET simply by running

```
dsd prepare_subtomos 10499_22k_box210_angpix1.7.star --datadir /work/jpma/luo/tomo/10499/ --angpix 1.7 -o opus/ \
--tilt-step 3 --tilt-range 60
```
The ```--datadir``` refers to the directory storing the image tilt series dataset, while ```--angpix``` refers to the angstrom per pixel, ```-o``` then specifies an output directory (which is dummy), and ```--tilt-step 3 --tilt-range 60``` specify the step and range of tilt angles. With ```--tilt-step 3 --tilt-range 60```, the command will write defocus for (60*2)/3+1, i.e., 41 tilts into ctf starfile. If the number of tilts of a subtomogram is less than 41, the scale parameters for the missing tilts (without defocus values) will be set to zero.

This command will create a new folder ```subtomos``` under the directory that you issue this command, which is ```10499_22k_box210_angpix1.7.star``` in this case.
The starfile containing metadata for all subtomos will be stored in the ```subtomos/subtomos.star```. Each subtomogram will also has its own starfile ```xxxx_subtomo.star``` and ```xxxx_ctf.star```, which contain the tilt angles and the ctf data for each tilt of the subtomogram, respectively.

The subtomograms can then be reconstructed by running the ```reconstruct_subtomo.py``` script in the repositary of OPUS-ET ( https://github.com/alncat/opusTomo/blob/main/reconstruct_subtomo.py). This script will use the relion_reconstruct command from ```RELION/3.0.8``` to reconstruct subtomogram, make sure the command is accessible from your shell.
```
python /path/to/reconstruct_subtomo.py
```
Make sure that this command is executed in the parent folder of ```subtomos```, and the image series in ```xxxx_subtomo.star``` is accessible according to the path in the starfile from your execution folder (if it is a relative path).
### Pickle File Generation
After the subtomograms are reconstructed, you can prepare the pose pickle file by
```
dsdsh prepare subtomos.star 210 1.7
```
### Mask Creation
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
dsd train_tomo subtomos.star --poses subtomos_pose_euler.pkl -n 40 -b 8 --zdim 12 --lr 6e-5 --num-gpus 4 --multigpu --beta-control 1. -o . -r mask.mrc --split ribo_split.pkl --lamb 0.4 --bfactor 2. --valfrac 0.1 --templateres 192 --datadir /work/jpma/luo/tomo/10499/opus/subtomos/ --angpix 1.7 --downfrac 0.85 --estpose --plot
```
where ```--datadir``` specifies the root directory of subtomograms, ```--angpix``` specifies the angstrom per pixel of the subtomogram, and ```--estpose``` toggles on the network to estimate pose parameters, you can omit it if it doesn't work well.
To enable distributed data parallel, you should use the command:
```
torchrun --nproc_per_node=4 -m cryodrgn.commands.train_tomo_dist subtomos.star --poses subtomos_pose_euler.pkl -n 40 -b 8 --zdim 12 --lr 6e-5 --num-gpus 4 --multigpu --beta-control 1. -o . -r mask.mrc --split ribo_split.pkl --lamb 0.4 --bfactor 2. --valfrac 0.1 --templateres 192 --datadir /work/jpma/luo/tomo/10499/opus/subtomos/ --angpix 1.7 --downfrac 0.85 --estpose
```
Rember to **omit ```--plot```** for removing the plot overhead on ```rank == 0``` and improving training speed. 
With horovod installed, you can also train OPUS-ET using ```train_tomo_hvd```.

### Training on Tutorial Data
**If you are using the tutorial dataset on zenodo**, you can create a folder ```zribo8``` and execute the following command inside this folder:
```
dsd train_tomo ../subtomos.star --poses ../subtomos_pose_euler.pkl -n 50 -b 8 --zdim 8 --lr 5e-5 --num-gpus 4 --multigpu --beta-control 1.5 -o . -r ../mask.mrc --split ribo_split.pkl --lamb 1. --bfactor 3.5 --valfrac 0.0 --templateres 176 --datadir /work/jpma/luo/tomo/10499/drgn/subtomos96/subtomos/ --angpix 3.7 --downfrac 1. --estpose --ctfalpha 0 --ctfbeta 1 --plot
```
or
```
torchrun --nproc_per_node=4 -m cryodrgn.commands.train_tomo_dist ../subtomos.star --poses ../subtomos_pose_euler.pkl -n 50 -b 8 --zdim 8 --lr 5e-5 --num-gpus 4 --multigpu --beta-control 1.5 -o . -r ../mask.mrc --split ribo_split.pkl --lamb 1. --bfactor 3.5 --valfrac 0.0 --templateres 176 --datadir /work/jpma/luo/tomo/10499/drgn/subtomos96/subtomos/ --angpix 3.7 --downfrac 1. --estpose --ctfalpha 0 --ctfbeta 1
```
Note that we set valfrac to 0 since this is a small dataset with only 2990 subtomograms, and we are using a 4 gpu cluster here.
The training time per epoch is within 1 minute on 4xv100 gpu in this case.

## Result Analysis
After training, the latent space can be visualized and analyzed using similar procedures as in OPUS-DSD.
You can check https://github.com/alncat/opusDSD for reference.
### Sampling Latent Spaces
Suppose you are using the tutorial dataset, you can sample latent spaces first in the result folder using,
which uses ```config.pkl```, ```pose.N.pkl```, ```weights.N.pkl```, and ```z.N.pkl```.
```
dsdsh analyze . 36 8 20
```
In this command, the arguments after ```analyze``` are analysis hyperparameters:
* ```.``` - use the current directory as the result folder (where the training outputs are stored).
* ```36``` – analyze the model at epoch 36 (i.e., use the checkpoint saved after 36 epochs, i.e., weights.36.pkl and z.36.pkl).
* ```8``` – select the first 8 principal components from the principal component analysis on composition/conformation latent space (PCA).
* ```20``` – run k-means clustering with 20 clusters, and reconstruct 20 representative conformations (e.g., cluster centers or sampled states) from the latent space.

The sampling results will be written to the folders ```analyze.36``` and ```defanalyze.36```.

In this tutorial, the conformation decoder only estimates global rotations and translations, so we mainly focus on the analyses in the ```analyze.36``` folder.

Inside ```analyze.36/kmeans20```, you can find a file named ```umap.png```, which looks like,

<img width="640" height="480" alt="image" src="https://github.com/user-attachments/assets/3ed01af0-0ee5-451e-ac61-0ea40a43c1b6" />

This UMAP plot shows the low-dimensional embedding of the composition latent space, where each point corresponds to a subtomogram and texts indicate the 20 k-means clusters identified by OPUS-ET.

### Volume Reconstruction
You can then reconstruct the volumes for each cluster center using
```
dsdsh eval_vol . 36 kmeans 20 3.7 --flip
```
In this command, 
* ```.``` - use the current directory as the result folder (where the training outputs are stored).
* ```36``` – use the checkpoint saved at epoch 36 for volume reconstruction, i.e., weights.36.pkl.
* ```kmeans``` – tell OPUS-ET to reconstruct volumes based on the k-means clustering results in the latent space (i.e., use k-means cluster centers as representative states).
* ```20``` – use the 20 k-means clusters obtained in the previous analyze step (so it will reconstruct 20 representative volumes, one for each cluster).
* ```3.7``` - the Å/pixel of the reconstructed volumes. The output volumes will be saved as ```reference*.mrc``` under ```analyze.36/kmeans20/``` with this pixel size in the header.
* ```--flip``` – flip the handedness of the reconstruction (mirror the volumes) to match the desired chirality convention. In this tutorial, the handedness of the subtomograms is inverted relative to the true handedness of the 70S ribosome, so we flip them back. In other cases, you can omit this argument is the handnesses of subtomogram and specie are aligned.

After running this command, you will find the reconstructed cluster-center volumes in ```analyze.36/kmeans20/```, which should look like well-separated structural states of the 70S ribosome when visualized in a molecular graphics program (e.g. ChimeraX or UCSF Chimera).

<img width="520" height="416.5" alt="image" src="https://github.com/user-attachments/assets/773e4b7b-47c4-4710-ba6c-87002da640a7" />

The volumes are tiled on a 5x4 grid.
The reconstructed volumes are arranged on a 5 × 4 grid in row-major order.
Each volume is saved as referenceXX.mrc and placed:
* Row 1 (top): reference0.mrc, reference1.mrc, reference2.mrc, reference3.mrc, reference4.mrc
* Row 2: reference5.mrc, reference6.mrc, reference7.mrc, reference8.mrc, reference9.mrc
* Row 3: reference10.mrc, reference11.mrc, reference12.mrc, reference13.mrc, reference14.mrc
* Row 4 (bottom): reference15.mrc, reference16.mrc, reference17.mrc, reference18.mrc, reference19.mrc

Similarly, you may reconstruct volumes along different principal components (PCs) in composition latent space using
```
dsdsh eval_vol . 36 pc 3 3.7 --flip
```
This command reconstructs the 70S ribosome volumes along PC3. The resulting maps are stored in ```analyze.36/pc3/```.

### Subtomogram Selection
To obtain the subtomograms belonging to each k-means cluster, you can run:
```
dsdsh parse_pose ../subtomos.star 96 3.7 . 36 20
```
In this command,
* ```../subtomos.star``` - the original STAR file of subtomograms, containing coordinates, CTF info, and poses for all picked particles.
* ```96``` – the box size in pixels of the subtomograms in that STAR file (here: 96×96×96).
* ```3.7``` – the pixel size in Å/pixel for these subtomograms.
* ```.``` - the OPUS-ET result directory, here the current folder (where the training and analysis outputs are stored).
* ```36``` – the analysis epoch index, telling parse_pose to use the results from analyze.36/ (e.g. latent codes, clustering).
* ```20``` – the number of k-means clusters, matching the kmeans20 analysis (used to assign each particle to one of 20 clusters / classes and to write out filtered STAR files).
Conceptually, ```parse_pose``` takes the original subtomos.star, combines it with the OPUS-ET analysis at epoch 36 (k=20), and writes new STAR files that include OPUS-ET’s filtering / clustering information for each subtomogram. The STAR files for clusters are written to ```analyze.36/kmeans20/pre*.star```.

OPUS-ET also includes a set of tools for manipulating STAR files, which are detailed in https://github.com/alncat/opusTomo/wiki/Working-with-Warp. If you are filtering template matching results, you can build a clean population of the target species by selecting and combining the corresponding clusters.