## Introduction to the virtual multiplex registration wiki

This is an open source tool for fusion and registration of the 3D whole-brain multicolor images as seen in “CUBIC Chemical Landscape: Tissue-clearing Chemical Toolbox Toward Human Cell Atlas” Tainaka et al., 2017.

The pipeline consists of following three steps

1. The image fusion of multiple focus shift images, and the fusion of left arm and right arm images.
2. The intensity-based image registration to the standard image with structure images.
3. Transformation of the signal of the interest images into the space of standard image.

This tool is aimed to map the multiple brains with various fluorescent labels onto the single standard brain.
The implementation was designed to be memory efficient as far as possible.
The algorithm was developed by Tatsuya C. Murakami. Please refer the original paper "CUBIC Chemical Landscape: Tissue-clearing Chemical Toolbox Toward Human Cell Atlas" for the experimental schema.

## Requirements of software
The tool requires following MATLAB toolboxes and library.

1. Image Processing Toolbox
2. Parallel Computing Toolbox
3. Tools for NIfTI and ANALYZE image (https://jp.mathworks.com/matlabcentral/fileexchange/8797-tools-for-nifti-and-analyze-image)

In addition, external software 

ANTs (http://stnava.github.io/ANTs/, for registration)

is required to be installed. Please make sure your PATHs are correctly set!!
For help with the external MATLAB library and software, please refer to the software's websites.

All codes are written in MATLAB. It has only been tested on Linux (CENTOS 7) environment.


## Requirements for the folder structures
![illust](https://user-images.githubusercontent.com/22761361/26918937-d84930d2-4c6e-11e7-9c9b-2f4c775df435.png)

## Overview of software
![illust2](https://user-images.githubusercontent.com/22761361/29149902-1bf06b92-7db2-11e7-9e48-635090cb5d3f.png)

## Authorship
"CUBIC Chemical Landscape: Tissue-clearing Chemical Toolbox Toward Human Cell Atlas"

Kazuki Tainaka*, Tatsuya C. Murakami*, Etsuo A. Susaki, Chika Shimizu, Rie Saito, Kei Takahashi, Akiko Hayashi-Takagi, Hiroshi Sekiya, Yasunobu Arima, Satoshi Nojima, Masako Ikemura, Tetsuo Ushiku, Yoshihiro Shimizu, Masaaki Murakami, Kenji F. Tanaka, Masamitsu Iino, Haruo Kasai, Toshikuni Sasaoka, Kazuto Kobayashi, Kohei Miyazono, Eiichi Morii, Tadashi Isa, Masashi Fukuyama, Akiyoshi Kakita and Hiroki R. Ueda (* co-first author)
