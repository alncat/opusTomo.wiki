OPUS-TOMO can work with warp as it can reconstruct subtomograms and estimate their CTFs. 
WARP is a great tools for reconstructing subtomograms and CTFs. However, our current training procedure
requires input subtomograms without CTF correction, and per-particle CTF parameters, a little bit of modification of 
WARP's code is required.

Suppose you have exported the subtomograms by the modified WARP, then the training is similar as filtering 
template matching results.
