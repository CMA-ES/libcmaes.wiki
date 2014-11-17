A surrogate is a replacement model of the true original objective function. This surrogate can be learnt by using a machine learning algorithm from a reduced number of points collected from calls to the true objective function.

Surrogates are mostly useful when calling the true objective function is expensive. They provide a way to optimize the function while drastically reducing the overall number of calls.

Libcmaes supports surrogates and provide an easy way of setting them up. In libcmaes, the use of a surrogate requires two pieces:
- **a strategy**, that defines how and when to train the surrogate model, and when to exploit it. *Libcmaes provides a few well-tested strategies from the literature*. Experienced users can easily craft custom ones;

- **a machine learning algorithm**, and *libcmaes provides a ranking SVM implementation*. Other machine algorithms can be plugged to the framework without much difficulties.

This means that for non-expert users, it is rather straightforward to use surrogate in order to optimize expensive objective functions.

#### Quick start
Compile the libcmaes normally.

There's a ready to use / copy implementation of an effective surrogate strategy with ranking SVM available from the lib:
```
./examples/sample_code_surrogate_rsvm --help
```
The source code is in examples/surrogates/sample-code-surrogate-rsvm.cc.
The code derives the ACMSurrogateStrategy class and binds it to the ranking SVM implementation from rankingsvm.hpp

You can first try to reproduce the results below:
- Fsphere no exploitation
![fsphere_surr_noexploit](https://cloud.githubusercontent.com/assets/3530657/4544266/beaffe8c-4e31-11e4-84fd-17ea004711e5.png)
To reproduce:
```
./examples/sample_code_surrogate_rsvm -fname fsphere -ftarget 1e-10 -sigma0 0.5 -x0 2 -dim 10 -fplot surr.dat --no_exploit
python tests/cma_multiplt_surr.py surr.dat
```
- Fsphere with surrogate exploitation
![fsphere_surr](https://cloud.githubusercontent.com/assets/3530657/4544224/77c75916-4e31-11e4-91d7-889cfd6d6018.png)
To reproduce:
```
./examples/sample_code_surrogate_rsvm -fname fsphere -ftarget 1e-10 -sigma0 0.5 -x0 2 -dim 10 -fplot surr.dat
python tests/cma_multiplt_surr.py surr.dat
```

- Rosenbrock no exploitation
![rosenbrock_surr_noexploit](https://cloud.githubusercontent.com/assets/3530657/4544397/d0f54f2e-4e32-11e4-85bd-6c48c7b76603.png)
To reproduce:
```
./examples/sample_code_surrogate_rsvm -fname rosenbrock -ftarget 1e-10 -sigma0 0.5 -x0 2 -dim 10 -fplot surr.dat --no_exploit
python tests/cma_multiplt_surr.py surr.dat
```

- Rosenbrock with surrogate exploitation
![rosenbrock_surr](https://cloud.githubusercontent.com/assets/3530657/4544405/df681906-4e32-11e4-8e30-55ffebc42f27.png)

To reproduce:
```
./examples/sample_code_surrogate_rsvm -fname rosenbrock -ftarget 1e-10 -sigma0 0.5 -x0 2 -dim 10 -fplot surr.dat
python tests/cma_multiplt_surr.py surr.dat
```
- Elli no exploitation
![elli_surr_noexploit](https://cloud.githubusercontent.com/assets/3530657/4544509/dc5c2030-4e33-11e4-9ae6-284efbf42d34.png)
To reproduce:
```
./examples/sample_code_surrogate_rsvm -fname elli -ftarget 1e-10 -sigma0 2 -x0 2 -dim 10 -fplot surr.dat --no_exploit
python tests/cma_multiplt_surr.py surr.dat
```

- Elli with surrogate exploitation
![elli_surr](https://cloud.githubusercontent.com/assets/3530657/4544515/e572b1c0-4e33-11e4-8adf-e449134938c8.png)
To reproduce:
```
./examples/sample_code_surrogate_rsvm -fname elli -ftarget 1e-10 -sigma0 0.5 -x0 2 -dim 10 -fplot surr.dat
python tests/cma_multiplt_surr.py surr.dat
```

The next step is to replace the existing test functions with your own objective function and to first test how well the surrogate will be for this function. To do this, first run in test mode, i.e. with no exploitation of the model:
```
/examples/sample_code_surrogate_rsvm --no_exploit
```
or with the API:
```C++
optim.set_exploit(true)
```
This test mode trains the surrogate at every step of the optimization algorithm and reports on its error on each new set of points obtained from the true objective function. If your objective function is very expensive, you may just let it run for a few steps and / or test how well the ranking SVM does by sampling points from within your full function domain and running SVM on it. For applying the later, see the examples/surrogates/test-rsvm.cc file.

#### Using an external / custom machine learning algorithm
Using an external machine learning algorithm as surrogate requires a high-level understanding of the strategy framework within libcmaes.

A surrogate strategy derives from an optimization strategy, and add two new functions to it: train() and predict().

To use any machine learning algorithm as surrogate requires deriving one of the surrogate strategies, and filling up both train() and predict() functions. 

* C++
See [src/surrogates/rsvm_surr_strategy.hpp](https://github.com/beniz/libcmaes/blob/dev/src/surrogates/rsvm_surr_strategy.hpp) and [examples/surrogates/sample-code-surrogate-rsvm.cc](https://github.com/beniz/libcmaes/blob/dev/examples/surrogates/sample-code-surrogate-rsvm.cc) for an example that uses ranking SVM.

* Python
For an example of Python bindings for surrogates using Scikit-learn regressors, see [python/surrptest.py](https://github.com/beniz/libcmaes/blob/dev/python/surrptest.py). This is simpler than using straight C++ for testing new surrogates. Do not forget that it requires compiling the Python bindings.

#### Defining new strategies for surrogate training & exploitation

New strategies can be implemented by deriving one of the existing surrogate strategies. See src/surrogatestrategy.h and src/surrogatestrategy.cc for working examples.