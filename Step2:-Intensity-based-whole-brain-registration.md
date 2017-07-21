## Image registration

In our previous study, we demonstrated whole-brain registration followed by analysis of neural activities induced by environmental stimulation (Susaki et al., Cell, 2014). The registration process in this step is also based on the same strategy as Cell paper.

1. LSFM imaging of nuclei (used for registration) and fluorescent labels of your interests.
2. Downsampling of the stack image of nuclei


## Run image registration
'runANTsregistration.m' function. The required parameters are described in the script.
Before running the function, please make sure that PATHs to ANTs are correctly set. 