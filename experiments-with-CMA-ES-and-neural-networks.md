### This is a set of on-going experiments with ANN and CMA-ES

The branch https://github.com/beniz/libcmaes/tree/nn_ex (nn_ex) contains code for experimenting with artificial neural networks (ANN) and CMA-ES.

At the moment, there's built-in support for two public datasets from machine learning competitions:
* MNIST for handwritten digits recognition, http://www.kaggle.com/c/digit-recognizer
* Higgs boson challenge, https://www.kaggle.com/c/higgs-boson

The goal of these experiments is to assess the scaling of CMA-ES algorithms, and the coupling of CMA-ES with gradient information (so-called 'solution injection' procedure). The code for both experiments lies in the examples/ repository. From these results, it might be possible to research various improvements to CMA-ES and related algorithms, along with improvements for scaling beyond current capabilities.

At this stage, these experiments cannot be expected to be competitive with state-of-the art solutions.

In order to proceed with either experiment, here are the steps to follow:
````
git checkout nn_ex
./configure
make
cd examples/
````

**Note: the experiments below are voluntarily limited to a short number of optimization steps in order to yield fast reproducible examples**

#### MNIST
In order to learn and test over the MNIST dataset, you first need to download the data, either from Kaggle website, either from http://juban.free.fr/stuff/datasets/mnist/train.tar.gz and unzip/untar it to the repository. 

To train a single layer ANN with 100 hidden neurons over 9000 examples, testing it on 1000:
````
./nn_mnist -fdata train.csv -n 10000 -maxsolveiter 200 --with_gradient -testp 10 -hlayer 100
````
This uses 200 steps of sep-active-CMA-ES in 79510-D and uses one injected gradient solution at each step. The gradient is computed with standard back-propagation. It can be checked that back-propagation is bug-free:
````
./nn_mnist -fdata train.csv -check_grad
````

This should yield something close to:
````
````

Several other options are available, from plotting CMA-ES output, choosing among sigmoid and tanh (default) units, modifying sigma and lambda, there are listed with:
````
./nn_mnist --help
````

#### Higgs Challenge
Get the data either from Kaggle or from http://juban.free.fr/stuff/datasets/higgs/training.zip and unzip it to the repository. 

To train a single layer ANN with 30 hidden neurons over 10000 examples, testing it over 1000:
````
./nn_higgs -fdata training.csv -n 10000 -maxsolveiter 500 -testp 10 -hlayer 30
````
This uses 500 steps of sep-active-CMA-ES to directly optimize the AMS objective function in 992-D, and *no* gradient information. Note that the algorithm maximizes the AMS by minimizing its negation instead.

This should report something like:
````
**** training set:
precision=0.714672 / recall=0.705301 / accuracy=0.745444 / f1=0.709956
max ams=6.18563 / ams=0.400734

**** testing set:
precision=0.70864 / recall=0.703793 / accuracy=0.741 / f1=0.706208
max ams=0.775471 / ams=0.125018
````

For the run above, the sep-active-CMA-ES internals can be plotted:
![](http://juban.free.fr/stuff/datasets/higgs/higgs_h30_i500_t10000.png)
Note that the AMS is being maximized, so the f-value increases over time.