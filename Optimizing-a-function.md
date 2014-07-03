To find the minimum of an objective function is a four steps process: 
- define an objective function, 
- define a CMAParameters object that contains input details to the algorithm, 
- call on the optimizer,
- finally get a CMASolutions object that contains the optimization results.

These three steps are reviewed below.

An objective function is defined as a of type FitFunc:
```C++
FitFunc fsphere = [](const double *x, const int N)
{
  double val = 0.0;
  for (int i=0;i<N;i++)
    val += x[i]*x[i];
  return val;
};
```
where x is the vector of parameters to the objective function, and N its dimension. Therefore N is the dimensionality of the problem (see [[Practical-hints]] on how to deal with large parameter spaces).

```C++
int main(int argc, char *argv[])
{
  int dim = 10; // problem dimensions.                                                                    
  //int lambda = 100; // offsprings at each generation.
  //CMAParameters cmaparams(dim,lambda);
  CMAParameters<> cmaparams(dim);
  //cmaparams._algo = BIPOP_CMAES;                                                                        
  CMASolutions cmasols = cmaes<>(fsphere,cmaparams);
  std::cout << "best solution: " << cmasols << std::endl;
  std::cout << "optimization took " << cmasols._elapsed_time / 1000.0 << " seconds\n";
  return cmasols._run_status;
}
```

```C++
#include "cmaes.h"
#include <iostream>
using namespace libcmaes;
```