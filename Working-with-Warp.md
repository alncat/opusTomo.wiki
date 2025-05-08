OPUS-TOMO works with WARP which is a great tools for reconstructing subtomograms and estimating per-particle CTFs. 
WARP/M pipeline can generate high-resolution STA results.
# Install Modified WARP
However, our current training procedure works with input subtomograms without CTF correction, and per-particle CTF parameters. Hence, we should modify a little part of 
WARP's code to make it work with OPUS-TOMO!

You can checkout the warp code in my repository and switch to my branch: alncat, https://github.com/alncat/warp/tree/alncat.
You can then install the warp from source according to its tutorial.

Normally, we can start training OPUS-TOMO for filtering template matching results, i.e., the subtomograms with their orientations determined. 
Suppose you have exported the template matching results using WARP. The picked subtomograms and their corresponding CTF parameter files are normally under
the directory ```warp_tiltseries/subtomo```. You then have all the required inputs for training OPUS-TOMO. 

# Prepare Input Files

The training is similar as filtering template matching results.
