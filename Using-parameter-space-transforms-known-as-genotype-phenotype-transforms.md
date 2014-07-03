libcmaes supports a range of transforms from the original parameter space, referred to as 'phenotype' space, to an internal parameter space, referred to as 'genotype' space.

These transforms have a variety of usages, that can be combined:

- apply bound control to the original parameter space, see [Bounds on Parameters](https://github.com/beniz/libcmaes/wiki/Defining-and-using-bounds-on-parameters) for the steps for applying bounds only without diving into the more complex transforms;

- apply a linear or non-linear transformation to the phenotype space in order to achieve similar sensitivity across all parameters (see [Nikolaus Hansen's page](https://www.lri.fr/~hansen/cmaes_inmatlab.html#practical) for more hints about this);

- apply a custom transform, as needed by external applications.

These usages can all be achieved through the generic genotype / phenotype transformation scheme built in libcmaes.