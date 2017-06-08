## Introduction to the virtual multiplex registration wiki

This is an open source tool for fusion and registration for the volumetric images of light-sheet microscopy as seen in “Chemical Landscape for human cell atlas” Murakami et al., 2017.

The pipeline consists of following three procedures

1. The image fusion of multiple focus shift images, and the fusion of left arm and right arm images.
2. The intensity-based image registration to the standard image with structure images.
3. Transformation of the signal of the interest images into the space of standard image.


## Requirements
Our MATLAB programs require following toolboxes 

1. Image Processing Toolbox
2. Parallel Computing Toolbox
  
We assume that the required software (ANTS)

