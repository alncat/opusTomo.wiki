OPUS-TOMO can work with warp as it can reconstruct subtomograms and estimate their CTFs. 
WARP is a great tools for reconstructing subtomograms and CTFs. However, our current training procedure
requires input subtomograms without CTF correction, and per-particle CTF parameters. Hence, we should modify a little part of 
WARP's code to make it work with OPUS-TOMO!

You can checkout the warp code in .

Suppose you have exported the subtomograms by the modified WARP, then the training is similar as filtering 
template matching results.
