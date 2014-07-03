The library can output internal values during optimization and store them into a file for later visual inspection by a series of graphs.

While this is mostly useful for debug purposes and deep objective function and algorithms analysis, it is show below how to generate and interpret the data, as well as how to incorporate this functionality into external code.

For using the built-in visualization script you will need both Python and [Matplotlib](http://matplotlib.org/) on your system.

#### Visualization of optimization and convergence
As an example, we study the Rosenbrock function in 10-D using one of the library built-in testing tool:

```
cd tests
./test_functions --fname rosenbrock --dim 10 --fplot rosen10D.dat
python cma_multiplt.py rosen10D.dat
```

You should get a picture very similar to the one below:
![Rosenbrock 10-D](http://beniz.github.io/libcmaes/images/rosen10D.png)

Explanations:
- top left: fmin and sigma in internal parameter space;
- top right: the function parameter values, converging to their final values;
- bottom left: convergence of eigenvalues;
- bottom right: convergence of error covariance matrix.

#### Generating data from external code
