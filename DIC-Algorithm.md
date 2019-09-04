# Overview

In this section I provide a quick summary of the algorithm, which relies on defining the deformed subset via the 6 parameters below, or `q_k` in the code. 

<img src="images/Parameters.png" width="200">

If you can find the displacement of any point in the reference subset, you can use this to determine the coordinates of the deformed subset. The displacement here is defined as the number of pixels in the x & y direction a point in the reference subset is moved by to reach its location in the deformed image.

## Summary

The algorithm works to iteratively improve these parameters, as such it is redefining the deformed subset of the deformed image at each iteration. 

In order to classify an "improvement" of the parameters, the two regions have their correlation coefficient calculated, quantifying how closely they match.

This coefficient is improved iteratively via the Newton-Raphson method, until it converges. 

At which point we know that our deformed subset matches our reference subset well and we can use the `u` & `v` value to give the x and y displacement.

A new reference subset is then chosen and the process is repeated.

## Defining the deformed subset

<img src="images/Deformation.png" width="500">

In this image P is the point in the centre of the subset, in the MATLAB code this is `Xp`, `Yp`.

u(P) is the x component of the displacement field, at the point P.

v(P) is the y component of the displacement field, at the point P.

The displacement field gives a value of displacement to every coordinate.
We can find the displacement of any point in this subset, Q, via a taylor series expansion about the point P.
This is given to us as the following.

<img src="images/DisplacementField.png" width="300">

Here u(Q) is the x displacement for any other point in the subset.

du(P)/dx is how much the x displacement field changes with changes in x in the subset, at the point P. 

du(P)/dy is how much the x displacement field changes with changes in y in the subset, at the point P. 

Delta x and delta y denotes the separation of point Q, from the point P, in the reference subset. 

The multiplication of these values allow us to estimate the x displacement of any point in the reference subset. The same applies to the y displacement.

Being able to define the displacement of any point in the reference subset through the use of these 6 parameters allows us to define a region in the deformed image to be our deformed subset. This is expanded on with reference to the MATLAB code below.

# Matlab

## Initialise
`Xmin`, `Ymin` & `Xmax`,`Ymax` indicate the start and end coordinates of the reference image to be iterated over.

`Xp`,`Yp` are the current point of interest. The point P in the above image, it will be the centre of the subset.

## Initial guess
`q_0` are the initial parameters to be optimised.

These are (doc image 1)[u, v, du/dx, du/dy, dv/dx, dv/dy]. Only u & v can be supplied through `ini_guess`.

All u & v within the range(-15 to +15) of the initial guess are checked, through the sum of their differences squared. Note: the deformed subset here is square?

## Fit spline
The spline fitting used here is one that suits gridded data. This function is used to generate an image?(what data type?)of higher resolution than the original deformed image. Data points are interpolated between the pixels. This apparently allows for greater accuracy to the sub pixel level.

## Correlation loop
`yy` & `xx` are used to iterate through all the pixels(not on the edge) and calculate their respective parameters (12 output data points).

Set current parameters `q_k`, to last iterations parameters.

### NR optimisation
Here we iterate until it is converged or stopping criteria is met.
This uses the newton raphson method.
In this process the correlation coefficient is calculate via approximation.

### C first order
So here is where things get kinda confusing I think.
Like James mentioned, i think this function can return multiple objects and execute extra code depending on how it is called.
The first part calculates our correlation coefficient C.
The second part calculates the gradient of C.
The third part calculates the hessian of C.
Each of these pieces are used to perform the Newton-Raphson iteration method.

To calculate C we need to compare our reference subset with the deformed subset, keeping in mind this deformed subset changes with each iteration. As we are improving those parameters which define the deformed subset to best match our reference subset.

Here we are finding a set of x,y coordinates that will locate and define the deformed subset in the deformed image. The deformed image is now the object calculated using the spline function.
#### explanation
```Matlab
    % i and j will define the subset points to be compared.
    i = -floor(subset_size/2) : 1 : floor(subset_size/2);
    j = -floor(subset_size/2) : 1 : floor(subset_size/2);
```
This defines a square subset centred on our `Xp`,`Yp` points. The x-axis is now defined by i. The y-axis is now defined by j.
```Matlab
    % I_matrix and J_matrix are the grid of data points formed by vectors i and j
    [I_matrix,J_matrix] = meshgrid(i,j);
```
*show what this looks like
<img src="images/IJ_Matrix.png" width="200">


```Matlab
    % Store the number of points in the subset
    N = subset_size.*subset_size;
```
    
```Matlab
    % Reshape the I and J from grid matrices into vectors containing the (x,y) coordinates of each point
    I = reshape(I_matrix, 1,N);
    J = reshape(J_matrix, 1,N);
```
`I` & `J` are basically two 1xN arrays. Together they give the i,j coordinates for all points in the subset.
    
```Matlab
    % Since the deformed subset is not a rectangular grid this forces us to write out 
    % every x coordinate in vector X and every corresponding y in vector Y
    X = Xp + u + I + I.*du_dx + J.*du_dy;
    Y = Yp + v + J + J.*dv_dy + I.*dv_dx;
```
We now transform each point in this square subset, into its x,y coordinates in the deformed image, according to the `q_k` parameters.

These equations are based on the series expansion shown in the overview. 

u(i,j) = u(Xp) + I*du/dx + J*du/dy

*u(Xp) = u

def_xy(Xp+i) = Xp + i + u(i,j)

To find the x coordinate of (Xp + i, from the reference subset) we find the displacement field at i, and add it onto the coordinate.