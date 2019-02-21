## Transformation of LSFM image stack with large data size 

Because currently available registration software is designed for relatively small data-size images of CT or MRI, the software is not capable of handling images with large LSFM data.
This is because too huge memory size is required for computation.

To handle LSFM data with GB scale, we designed this memory-efficient image transformation code.

## Run image transformation
'runwarpimage.m' function. The required parameters are described in the script. Before running the function, please make sure that PATHs to 'Tools for NIfTI and ANALYZE image ' are correctly set.


