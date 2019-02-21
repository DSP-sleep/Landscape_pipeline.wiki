## Image registration of LSFM whole-brain data

In our previous study, we demonstrated whole-brain registration followed by analysis of neural activities induced by environmental stimulation (Susaki et al., Cell, 2014). The registration process in this step is also based on the same strategy as the Cell paper.

The registration strategy:
* LSFM imaging of nuclei (for registration) and fluorescent labels of your interests.
* Downsampling of the stack image of nuclei.
* Intensity-based registration of downsampled image against a representative brain.
* Image transformation of the stack image of nuclei and fluorescent labels of your interests. (Step3)

Downsampling was performed to avoid memory overflow during the registration process. 
We also note that the higher resolution did not always end in the better registration result.

This can be explained by the intuition that individual differences are large when observed in micro-scale (e.g. celllular position, shape of blood vessel) but small when observed in macro-scale (e.g. shape of hippocampus, alignment of cortical layer in cerebrum).

Therefore, we designed our code so that users can easily define the ratio of downsampling.

For the registration, advanced normalization tools (ANTS, Avants et al., 2011) is used, which have proved successful in resolving a number of image registration issues (Murphy et al., IEEE Trans. Med. Imaging, 30, 2011). 

In this step, the affine matrix and the deformation fields are produced, which are necessary to transform the stack image in Step3.


## Run image registration
'runANTsregistration.m' function. The required parameters are described in the script.
Before running the function, please make sure that PATHs to ANTs are correctly set. 