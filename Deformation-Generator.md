# Speckle image generator

These functions allow for the generation of speckle images.
Images are generated via the use of a vector graphics library pycairo.
This allows for image transformations without the need for interpolation or resampling error consideration.
Precision necessary when measuring accuracy of DIC algorithm to sub-pixel level. 
The x and y displacements can then be calculated precisely according to the transformation.

Requires pycairo & pkg-config
Refer here: https://pycairo.readthedocs.io/en/latest/getting_started.html

## Parameters
Matrix transforms used for deformations
[a1, c3, e5,
 b2, d4, f6,
  0, 0, 1] 
these numbers relate to the .Matrix(1,2,3,4,5,6) variables

 x' = a1*x + c3*y + e5
 y' = d4*y + b2*x + f6

 (a1&d4):provide scale
 (c3&b2):provide shear
 (ef+f6):provide translation

## From command line