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
Here we are finding a set of (x,y) coordinates that will locate and define the deformed subset in the deformed image. The deformed subsets values at these coordinates are found using the spline function.

#### Defining the deformed subset

This defines a square reference subset centred on our `Xp`,`Yp` points. The x-axis is now defined by i. The y-axis is now defined by j.
```Python
i = np.arange(-half_subset, half_subset + 1, dtype=int)
j = np.arange(-half_subset, half_subset + 1, dtype=int)
```
Together `I_matrix` and `J_matrix` form the set of all coordinates that describe the subset. For clarity a visualisation of these array objects is provided.

```Python
    self.I_matrix, self.J_matrix = np.meshgrid(i, j)
```
<img src="images/IJ_Matrix.png" width="200">

`I` & `J` are flattened for calculation. Together they give the (i,j) coordinates for all points in the subset.

```Python
self.N = self.subset_size * self.subset_size
		
self.I = np.reshape(self.I_matrix, (1, self.N), 'F')
self.J = np.reshape(self.J_matrix, (1, self.N), 'F')

```
We now transform each point in this square subset (i,j), into its (x,y) coordinates in the deformed image, according to the `q_k` parameters.
    
```Python
self.X = Xp + u + self.I + np.multiply(self.I, du_dx) + np.multiply(self.J, du_dy)
self.Y = Yp + v + self.J + np.multiply(self.J, dv_dy) + np.multiply(self.I, dv_dx)
```

These equations are based on the taylor series approximation of the displacement field shown in the overview. Below u(Xp,Yp) is the equivalent of u(P) seen in the overview, and so its x displacement is simply u.

<img src="images/disp_ij.png" width="300">


.


<img src="images/def_ij.png" width="300">

We choose a point, (Xp,Yp) + (i,j), in the reference subset. To find its x coordinate we determine the displacement field at (i,j), which is given by u(i,j), and add it onto the current x coordinate, Xp + i. The x and y component are calculated separately.

#### Correlation coefficient C

#### Gradient

#### Hessian