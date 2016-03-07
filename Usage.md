The visually lossless/lossy coding system here is based on OpenJPEG. It is augments the command-line interface of OpenJPEG JPEG2000 encoder, opj_compress; meanwhile the other command-line command stays the same.

# opj_comress
## Description
This is an augmented version of OpenJPEG 's original opj_compress. All the command-line argument/flags works here. See the OpenJPEG's project page([link](https://github.com/uclouvain/openjpeg/wiki/DocJ2KCodec)) for detail. Here we only list the added command-line arguments.
### Usage
```
opj_compress ...
```
```
-v <file>
```
 This flag turns on the visual coding. Note that this flag implies `-I` flag(irreversible transform) and overwrite `-r -q` which targets certain bit rate or PSNR. The additional arguments is a file that contains coding parameters for desired JND(just-noticeable difference) level. The parameter file is organized as 
> JND coding File Formatting
> ```
-stepsize
0.00268,0.00154,0.00154,0.00167,0.00180,0.00180,0.00204,0.00245,0.00245,0.00283,0.00351,0.00351,0.00712,0.01498,0.01498,0.03811;
0.00276,0.00237,0.00237,0.00237,0.00390,0.00390,0.01477,0.01152,0.01152,0.06996,0.51169,0.51169,0.51170,0.51169,0.51169,0.51169;
0.00262,0.00236,0.00236,0.00300,0.00370,0.00370,0.00456,0.00470,0.00470,0.00633,0.00818,0.00818,0.51171,0.51167,0.51167,0.51171
-lin_model_slope
0.00434,0.00434,0.03931,0.00155,0.00155,0.00204,0.00064,0.00064,0.00113,0.00038,0.00038,0.00024,0.00059,0.00059,0.00048,0.00000,
-lin_model_intercept
3.72284,3.72284,9.47288,0.87157,0.87157,1.77078,0.60847,0.60847,0.70214,0.44754,0.44754,0.50589,0.38269,0.38269,0.41529,0.68559
;130.99362,130.99362,130.99215,130.99390,130.99390,130.99458,2.94952,2.94952,17.91066,0.99801,0.99801,3.78068,0.60770,0.60770,0.60751,0.70607;
130.98649,130.98649,130.99693,2.09309,2.09309,130.99723,1.20292,1.20292,1.61979,0.94640,0.94640,1.16637,0.60452,0.60452,0.76749,0.66981
```
>All the stepsize and linear model parameter are organized Y;Cb;Cr, and within each component, is orgnized as HH1,HL1,LH1,HH2,HL2,LH2,....,HH5,HL5,LH5,LL5(currently only supports 6-level DWT transformation). 


### Example
```
opj_compress -i input.bmp -o output.jp2 -v vt1_parameters 
```



