libcmaes supports a safe scheme for constrained optimization. This scheme only supports box-type bounds on the objective function parameters.

The library supports a range of transformations of the objective function parameters, referred to as phenotype / genotype transforms. This mechanism is explained in more detailed in [Genotype/Phenotype](https://github.com/beniz/libcmaes/wiki/Using-parameter-space-transforms-known-as-genotype-phenotype-transforms). Box-type bounds are part of those transforms but at this stage the following code is directly applicable to most needs:

