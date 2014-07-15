Libcmaes automatically scales the number of threads according to the running platform capabilities (e.g. computer cores). There are two types of mulithreaded operations:

1. matrix / matrix and matrix / vector operations, through Eigen3
2. the objective function is evaluated in parallel for several offsprings, by default.

VERY IMPORTANT: 2. requires that the objective function is designed so that it is thread-safe. Correct behavior cannot be certified otherwise, unless you either:

* tell the library to deactivate the parallel evaluation of the objective function:


* wrap the relevant section of the objective function code with protective mutexes;
* wrap the whole objective function with protective mutexes, here is an example:



