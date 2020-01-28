# Flexible modelselection

Following up on one of our [very first GSoC (2011) projects](https://opensource.googleblog.com/2011/09/shogun-aims-high-with-google-summer-of.html), this project intends to clean up, unify, extend, and scale-up Shogun's modelselection and hyper-parameter tuning framework.
It is a cool mixture of modernizing existing code, using multi-threaded (and potentially distributed) concepts, and playing with black-box optimization frameworks.

### Mentors
 * [Heiko](Heiko%20Strathmann) (github: [karlnapf](https://github.com/karlnapf), IRC: HeikoS)
 * [Sergey](Sergey%20Lisitsyn) (github: [lisitsyn](https://github.com/lisitsyn), IRC: lisitsyn)
* Gil (github: [gf712](https://github.com/gf712)

### Difficulty & Requirements
Medium to advanced. Depends on ambitions, but we are flexible on student's abilities.

You need to know about
 * Modelselection basics (x-validation, search-algorithms, implementation)
 * Shogun's old modelselection framework (check the master branch, as this has been removed from develop)
 * Shogun's parameter framework
 * C++ (we want to use modern C++, so read up on mix-ins, concepts, and friends)
 * Optimisation frameworks like [MOE](https://github.com/Yelp/MOE) or [cma-es](http://en.wikipedia.org/wiki/CMA-ES)
 * Knowledge of other libraries' approaches ([sklearn](http://scikit-learn.org/stable/model_selection.html), [MLPack](http://www.mlpack.org/gsocblog/cross-validation-and-hyper-parameter-tuning-summary.html))

### Details

#### X-validation v2
Every learning algorithm (`CMachine` subclass) should work with x-validation ... fast!
This is completely independent of any hyper-parameter tuning.

* All model classes should be systematically tested with x-validation, see [issue](https://github.com/shogun-toolbox/shogun/issues/3732). This is similar to the [trained model](https://github.com/shogun-toolbox/shogun/blob/develop/tests/unit/base/trained_model_serialization_unittest.cc.jinja2) tests.
* Identify models that do only perform **read-only** operations on the features (this will be all models later, depending on the progress of[features-detox project](GSoC_2018_project_detox)).
* Enable multi-core x-validation using openmp or std::thread, via cloning of the underlying learning machine, but with shared features (memory efficiency!).
* Carefully test the chosen models for race-conditions, memory errors, etc.
* Add algorithms on a one-by-one basis.
* Generalise code of the "trained model serialization" tests to a "trained model" tests, where multiple things can be checked for the trained models (serialization, x-validation for now).
* Make sure model-selection has a progress bar, is stoppable, continue-able, etc. See also the [black-box project](GSoC_2018_project_inside_blackbox)

We recently started pushing the use of modern C++ concepts for overload dispatching, mixins, concepts and more. Elegant solutions to the cross-validation problem using such are of course highly welcome :)

#### A clean API
We want to build  a better way to specify free parameters to learn, which overlaps with the [user experience project](GSoC_2018_project_usability).
The current way is to build parameter trees whose structure matches the learning machine, see e.g. [here](http://www.shogun-toolbox.org/notebook/latest/xval_modelselection.html#Model-selection-using-Grid-Search)
We would like to shop around other libraries for ideas on specifying this.

Potential API:

params = start().add("C", [1,2,3,4]).add("kernel::log_width", [1,2,3,4]).build()

And then of course from a string

params = parse("
{
"C": [1,2,3,4],
"epsilon": [0.01],
"kernel": <recursion>
}
")

Some steps:

* Review and compare other libraries ' approaches
* Collect the most common use cases (random search, grid-search, gradient search (e.g. in our Gaussian Process framework))
* Come up with a set of clean API examples / user stories for those cases
* Draft code how to implement this API. This will include ways to annotate the spaces that parameters live in, as well as whether gradients are available.
* Implement and test systematically
* Make sure it works nicely in all target languages.

#### Black box optimisation 

Bayesian optimisation and stochastic optimisation are powerful frameworks for blackbox optimisation. We aim to integrate bindings for both during the project. There is plenty of external libraries that do the algorithms for us, so this task is mostly about designing interfaces that tell Shogun to cross-validate the algorithm on the next set of parameters and reporting its performance. We aim for both [MOE](https://github.com/Yelp/MOE) and [CMA-ES](http://en.wikipedia.org/wiki/CMA-ES).


### Why this is cool
There is hardly any algorithm without free parameters.
Currently Shogun only has brute force search to tune them automatically.
While this works for SVMs, it it hopeless for anything more than 2 parameters.
Certainly, a clean and easy way to quickly tune parameters would massively boost Shogun's usability.
The project spans a huge range on topics within and outside of Shogun, including framework internals as well as cutting edge algorithms for optimisation. Super interesting even for ourselves.
Be ready to learn a lot.

### Useful resources
 * Shogun's modelselection [classes](http://shogun.ml/CModelSelection)
 * [Parameter trees](http://shogun.ml/CModelSelectionParameters)
 * [MOE](https://github.com/Yelp/MOE) are a plus
 * [CMA-ES](http://en.wikipedia.org/wiki/CMA-ES)
 * [entrance task on testing xvalidation](https://github.com/shogun-toolbox/shogun/issues/3732)