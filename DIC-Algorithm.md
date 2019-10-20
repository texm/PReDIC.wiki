# Overview
Digital Image Correlation is a method used to measure precisely the changes between a series of images.
This algorithm has been developed and tested with the use case of measuring strain fields on an object over time.
Test image sets include a reference image, digitally generated with a random speckle pattern, and a deformed image being the same image distorted by ? some set of parameters.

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

# Execution

Here we outline some of the relevant code for clarity.

## Setting parameters
`Xmin`, `Ymin` & `Xmax`,`Ymax` indicate the start and end coordinates of the set of reference images to be iterated over.

`Xp`,`Yp` are the current point of interest. With relation to the discussion earlier, this is the point P in the above image, it will be the centre of the subset.

## Initial guess
`q_0` are the initial parameters to be optimised.

<img src="images/Parameters.png" width="200">

Only u & v can be supplied through `ini_guess`.

All u & v within the range(hardcoded as -15 to +15) of the initial guess are checked. These values are used to define a reference subset and deformed subset. The sum of the differences squared between these images is used to determine the value of u & v that is most closely correlated. These values work as the starting point for the main execution of the algorithm.

## Spline interpolation

A spline is used to interpolate pixel values at points between those given by the images grid of pixels. This is necessary when defining the deformed subset as the grid which describes it will likely relate to sub-pixel coordinates.
We have chosen to use `RectBivariateSpline` from the `scipi.interpolate` package. This spline function fits to gridded data, is defined over 2 variables and can be specified up to an order of 5. It also includes methods for determining the derivative at specified coordinates, necessary for the algorithm.

## Main loop

Variables `yy` & `xx` are used to iterate through all the subset defining coordinates between `Xmin`,`Ymin` & `Xmax`,`Ymax`.
At each coordinate the parameters `q_k` defining the deformed images displacement are calculated.

### Newton-Raphson iteration

Parameters `q_k` are optimised via the Newton-Raphson root finding algorithm. This algorithm relies on the determination of xyz of the deformed and reference subsets. Parameters are updated according to a. This iterates until parameters have converged according to the stopping criteria.

This uses the Newton-Raphson iteration method. Defined below

<img src="images/NR.png" width="300">


 .


<img src="images/NRP.png" width="300">

*I think this may be slightly wrong. The hessian and gradient are of an object that relates to the correlation coefficient, so shouldn't just be Q.

This is expressed in the code as:

```Python
delta_q = np.linalg.lstsq(HESS,(-GRAD_last), rcond=None)       # Find the difference between q_k+1 and q_k
self.q_k = self.q_k + delta_q[0]                               # q_k+1 = q_k + delta_q[0]
C, GRAD, HESS = self.cfo.calculate(self.q_k, self.Xp, self.Yp) # Compute new values
```
The stopping criteria relies on the convergence of the correlation coefficient and the change in sum of the parameters.

```Python
# Check to see if the values have converged according to the stopping criteria
if n > self.Max_num_iter or (abs(C-C_last) < self.TOL[0] and all(abs(delta_q[0]) < self.TOL[1])):
    optim_completed = True
```

### C first order
So here is where things get kinda confusing I think.
Like James mentioned, I think this function can return multiple objects and execute extra code depending on how it is called.
The first part calculates our correlation coefficient C.
The second part calculates the gradient of C.
The third part calculates the hessian of C.
Each of these pieces are used to perform the Newton-Raphson iteration method.

To calculate C we need to compare our reference subset with the deformed subset, keeping in mind this deformed subset changes with each iteration. As we are improving those parameters which define the deformed subset to best match our reference subset.

Here we are finding a set of (x,y) coordinates that will locate and define the deformed subset in the deformed image. The deformed image is now the object calculated using the spline function.


#### Defining the deformed subset

This defines a square subset centred on our `Xp`,`Yp` points. The x-axis is now defined by i. The y-axis is now defined by j.
```Matlab
    % i and j will define the subset points to be compared.
    i = -floor(subset_size/2) : 1 : floor(subset_size/2);
    j = -floor(subset_size/2) : 1 : floor(subset_size/2);
```
I show what I think the `I/J_matrix` objects look like below.

```Matlab
    % I_matrix and J_matrix are the grid of data points formed by vectors i and j
    [I_matrix,J_matrix] = meshgrid(i,j);
```
<img src="images/IJ_Matrix.png" width="200">

`I` & `J` (below, not the ones above!) are basically two 1xN arrays. Together they give the (i,j) coordinates for all points in the subset.

```Matlab
    % Store the number of points in the subset
    N = subset_size.*subset_size;

    % Reshape the I and J from grid matrices into vectors containing the (x,y) coordinates of each point
    I = reshape(I_matrix, 1,N);
    J = reshape(J_matrix, 1,N);
```
We now transform each point in this square subset (i,j), into its (x,y) coordinates in the deformed image, according to the `q_k` parameters.
    
```Matlab
    % Since the deformed subset is not a rectangular grid this forces us to write out 
    % every x coordinate in vector X and every corresponding y in vector Y
    X = Xp + u + I + I.*du_dx + J.*du_dy;
    Y = Yp + v + J + J.*dv_dy + I.*dv_dx;
```

These equations are based on the taylor series approximation of the displacement field shown in the overview. Below u(Xp,Yp) is the equivalent of u(P) seen in the overview, and so its x displacement is simply u.

<img src="images/disp_ij.png" width="300">


.


<img src="images/def_ij.png" width="300">

We choose a point, (Xp,Yp) + (i,j), in the reference subset. To find its x coordinate we determine the displacement field at (i,j), which is given by u(i,j), and add it onto the current x coordinate, Xp + i. The x and y component are calculated separately.

#### Correlation coefficient C

#### Gradient

#### Hessian