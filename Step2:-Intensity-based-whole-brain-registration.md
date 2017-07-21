## Image registration of LSFM whole-brain data

In our previous study, we demonstrated whole-brain registration followed by analysis of neural activities induced by environmental stimulation (Susaki et al., Cell, 2014). As shown below, the registration process in this step is also based on the same strategy as Cell paper.

The registration strategy:
1. LSFM imaging of nuclei (for registration) and fluorescent labels of your interests.
2. Downsampling of the stack image of nuclei (to avoid memory overflow during the registration process).
3. Intensity-based registration of downsampled image against a representative brain.
4. Image transformation of the stack image of nuclei and fluorescent labels of your interests. (Step3)

For the registration, advanced normalization tools (ANTS, Avants et al., 2011) is used, which have proved successful in resolving a number of image registration issues (Murphy et al., IEEE Trans. Med. Imaging, 30, 2011). 

In this step, the affine matrix and the deformation fields are produced, which are necessary to transform the stack image in Step3.


## Run image registration
'runANTsregistration.m' function. The required parameters are described in the script.
Before running the function, please make sure that PATHs to ANTs are correctly set. 