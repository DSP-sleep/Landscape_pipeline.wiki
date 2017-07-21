## Multiple focus shift imaging and image fusion
Because of the Gaussian shape of a light sheet, the deteriorated image qualities in the regions other than focal point are unavoidable.

The simple solution to circumvent this issue is horizontal scanning of the thinnest part of the light sheet. This scanning is commonly performed with combining post-image processing to fuse the images taken with different focal points.

Currently, there are numbers of algorithms available to fuse the images (e.g. maximum intensity projection, entropy-based fusion). In those algorithms, we chose computationally less intensive, but robust content-based image fusion algorithm (Preibisch et al., 2008).  

In this step, the images taken with left- and right-arm of LSFM can be fused if image stacks of both sides are available.

If you would like to skip this process, make "Fusion" folder just under "WL_*" folder. Then, move your image stacks renamed as 00000.tif, 00001.tif, 00002.tif, ..., into Fusion folder. 

## Run image fusion
'sheetposfusion.m' function. The required parameters are described in the script.
