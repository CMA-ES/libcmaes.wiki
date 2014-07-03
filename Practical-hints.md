CMA-ES requires two components from the user:
- the initial start point x0;
- the initial value for sigma, the so-called step-size or error guess.

See https://www.lri.fr/~hansen/cmaes_inmatlab.html#practical for another set of detailed useful advices by Nikolaus Hansen on how to best use CMA-ES.

#### Choosing the initial step-size sigma and initial starting point x0
the optimum that is looked after should better not be far away from the interval [x0 - sigma0, x0 + sigma0] in each dimension, where distance is defined by sigma0.

#### How to best choose among algorithms and restart strategies
TODO

#### Dealing with large parameter spaces
TODO

#### Fixing one or more parameter values
TODO