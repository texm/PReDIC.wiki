# Overview
![](images/Deformation.png)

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
