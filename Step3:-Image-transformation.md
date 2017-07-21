## Transformation of LSFM image stack with large data size 

Because currently available registration software is designed for relatively small data-size images of CT or MRI, the software is not capable of handling images with large data size as image stacks of LSFM.

Since keeping single-cell resolution is essential to achieve whole-brain-scale single-cell analysis, the image-transforming software is demanded which is capable of handling GB or TB of LSFM data. 

The registration software fails to transform images with large data size due to the huge memory size required for computation. Therefore, we designed the code as far as memory-efficient.

## Run image transformation
'runwarpimage.m' function. The required parameters are described in the script. Before running the function, please make sure that PATHs to 'Tools for NIfTI and ANALYZE image ' are correctly set.


