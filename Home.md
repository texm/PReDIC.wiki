# Overview
Digital Image Correlation is a method used to measure precisely the changes between a series of images.
This algorithm has been developed and tested with the use case of measuring strain fields on an object over time.
Test image sets include a reference image, digitally generated with a random speckle pattern, and a deformed image being the same image with some level of distortion applied.

## Summary
This algorithm works by defining a subset of the reference image, and trying to find a best match for this subset in the deformed image. 

Each reference subset is defined by it's centre point. The full collection of reference subset centre points will cover every pixel in an image, excluding a portion of its border, as necessary to have the subsets fully defined within the image.

The displacement here is defined as the number of pixels in the x & y direction the centre point in the reference subset is moved by to reach its location in the deformed image. After having found a match for all of the subsets, the displacements of each centre point covered by these subsets is known.

The deformed subset is a region in the deformed image we wish to match to the reference subset.
The deformed subset is defined by the six parameters below `q_k`.

<img src="images/Parameters.png" width="200">

These parameters describe a displacement field, this allows us to compare the values at a set of coordinates in the deformed image with those in the reference subset. The displacement field and it's parameters are more fully defined in following sections.

The algorithm works to iteratively improve these parameters, as such it is redefining the deformed subset of the deformed image at each iteration. 

In order to classify an "improvement" of the parameters, the two regions have their correlation coefficient calculated, quantifying how closely they match.

This coefficient is improved iteratively via the Newton-Raphson method, until it converges. 

At which point we know that our deformed subset matches our reference subset well and we can use the `u` & `v` value to give the x and y displacement.

A new reference subset is then chosen and the process is repeated.

## Displacement field

<img src="images/Deformation.png" width="500">

> Source: https://www.sciencedirect.com/science/article/pii/S0030402616310348?via%3Dihub

In this image P is the point in the centre of the subset, in our code this is `Xp`, `Yp`.

u(P) is the x component of the displacement field, at the point P.

v(P) is the y component of the displacement field, at the point P.

The displacement field gives a value of displacement to every coordinate in our reference subset.
We can find the displacement of any point in this subset, Q, via a taylor series expansion about the point P.
This is given to us as the following.

<img src="images/DisplacementField.png" width="300">

Here u(Q) is the x displacement for any other point in the reference subset.

du(P)/dx is how much the x displacement field changes with changes in x in the subset, at the point P. 

du(P)/dy is how much the x displacement field changes with changes in y in the subset, at the point P. 

Delta x and delta y denotes the separation of point Q, from the point P, in the reference subset. 

The multiplication of these values allow us to estimate the x displacement of any point in the reference subset. 

The same applies to parameter v and the y displacement.

Being able to define the displacement of any point in the reference subset through the use of these 6 parameters allows us to define a region in the deformed image to be our deformed subset.
