This tutorial show you how to convert M's 2D particle image series to subtomograms for training OPUS-TOMO!

The dataset used in this tutorial is the high resolution subtomogram averaging (STA) result from EMPIAR 11843 https://www.ebi.ac.uk/empiar/EMPIAR-11843/ . You can download the second dataset (Image tilt-series subtomograms of ribosomes extracted from EMPIAR-10499 at intramolecular scale, medium box, small pixel) from the server. You should also download the starfile for this dataset from https://ftp.ebi.ac.uk/empiar/world_availability/11843/data/starfiles/, which is named as 10499_22k_box210_angpix1.7.star .

The input image tilt series are assumed to have ***the same number of tilts*** for each subtomogram. In this case, the tilt range is between -60 and 60, with a step of size 3.

The input image tilt series can be converted to formats for OPUS-TOMO simply by running

```
python -m cryodrgn.commands.prepare_subtomos 10499_22k_box210_angpix1.7.star --datadir /work/jpma/luo/tomo/10499/ --angpix 1.7 -o opus/
```
The ```--datadir``` refers the directory storing the image tilt series dataset, while ```--angpix``` refers the angstrom per pixel, ```-o``` then specifies an output directory (which is dummy).

This command will create a new folder ```subtomos``` under the directory which contains ```10499_22k_box210_angpix1.7.star```.
The starfile containing metadata for all subtomos will be stored in the ```subtomos/subtomos.star```. Each subtomogram will also has its own starfile ```xxxx_subtomo.star``` and ```xxxx_ctf.star```, which contain the tilt angles and the ctf data for each tilt of the subtomogram, respectively.

The subtomograms can then be reconstructed by running the reconstruct_subtomo.py script in the repositary. This script will use the relion_reconstruct command from relion/3.0.8 to reconstruct subtomogram!