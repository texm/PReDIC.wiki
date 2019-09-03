# Overview
![](images/Deformation.png)

In this image P is the point in the centre of the subset, in the MATLAB code this is Xp, Yp.
u(P) is the x component of the displacement field. v(P) is the y component of the displacement field. The displacement field gives a value of displacement to every coordinate.
We can find the displacement of any point in this subset via a taylor series expansion.
This is given to us as the following.

Here u(Q) is the x displacement for any other point in the subset. du(P)/dx is how much the x displacement field changes with changes in x in the subset. du(P)/dy is how much the x displacement field changes with changes in y in the subset. If we multiply each of these by the x and y difference from P of point Q in the reference subset (delta x,y). Then we can estimate the x displacement of any point in the reference subset. This allows us to define a region in the deformed image to be our deformed subset.

These parameters are iteratively improved for every subset in the reference image. First they are used to define a deformed subset. This area then has its correlation coefficient calculated (A measurement for how closely they match). Through the newton raphson iteration method the parameters are changed until they converge. At this point we know that our deformed subset matches our reference subset well and we can use the u & v value to give the x and y displacement.

# Initialise
X<sub>min</sub>,Y<sub>min</sub> & X<sub>max</sub>,Y<sub>max</sub> indicate the start and end coordinates of the reference image to be iterated over.

X<sub>p</sub>, Y<sub>p</sub> are the current point of interest.
# Initial guess
q<sub>0</sub> are the initial parameters to be optimised.

These are [u, v, du/dx, du/dy, dv/dx, dv/dy]. Only u & v can be supplied.

All u & v within the range(-15 to +15) are checked, through the sum of their differences squared. Note: the deformed subset here is square?

# Fit spline
The spline fitting used here is one that suits gridded data. This function is used to generate an image? of higher resolution that the original deformed image. Data points are interpolated between the pixels. This apparently allows for greater accuracy to the sub pixel level.

# Correlation loop
yy & xx are used to iterate through all the pixels(not on the edge) and calculate their respective parameters (12 output data points).

Set current parameters q<sub>k</sub> to last iterations parameters.

## NR optimisation
Here we iterate until it is converged or stopping criteria is met.
This uses the newton raphson method.
In this process the the correlation coefficient is calculate via approximation.

## C first order
