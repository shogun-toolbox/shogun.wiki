# Inside that black box


...picking from [last year](https://gist.github.com/geektoni/6fa8ab3beb2c8593df1ddb64a89771c0), featuring 2017 student Giovanni as a mentor.

This project picks up Giovanni's great initiative to ["open the black box"](https://www.youtube.com/watch?v=yNn-zwfZtHU) of Shogun implementations.
The idea is simple and appealing: when calling an expensive C++ algorithm from e.g. a Python interface, it blocks until the call finishes ... which can take longer.
What we would like is all iterative algorithms to be:

* emitting their progress (how much was done? how much is left? how long will it take?)
* emitting the internals (residuals, partial results, convergence diagnostics)
* being stoppable (resulting in partially trained models that can be deployed!)

The foundations of this have been laid last year.
This year is about polishing and extending these ideas to the whole of Shogun and illustrate some cool use-cases.

### Mentors
 * [Heiko](Heiko%20Strathmann) (github: [karlnapf](https://github.com/karlnapf), IRC: HeikoS)
 * Giovanni (github: [geektoni](https://github.com/geektoni), IRC: geektoni )

### Difficulty & Requirements
**Easy to medium** 

You need know
 * C++
 * Shogun
 * RxCpp
 * Machine learning code basics (what are iterative algorithms)
 * openmp (optional)

### First steps

* Read some Shogun code of stoppable algorithms, e.g. [`CPerceptron`](https://github.com/shogun-toolbox/shogun/blob/develop/src/shogun/classifier/Perceptron.cpp), [`CCrossValidation`](https://github.com/shogun-toolbox/shogun/blob/develop/src/shogun/evaluation/CrossValidation.cpp#L239), or [`CMachineEvaluation`](https://github.com/shogun-toolbox/shogun/blob/develop/src/shogun/evaluation/MachineEvaluation.cpp#L143)
* Create a list of algorithms that have an iterative nature. This can be done via grepping for our progress bar, the stopping mechanics (`CSignal`), algorithms that use RxCpp, and generally reading the code base (there are lots of algorithms that are iterative but don't contain any of the mentioned mechanics. Example: [`ICA`](https://github.com/shogun-toolbox/shogun/blob/develop/src/shogun/converter/ica/FastICA.cpp#L133)
* Make sure every algorithm has a progress bar
* Make sure every algorithm is stoppable
* Make sure every algorithm **can continue to train** (requires some concept design before it is done)
* Write tests where you make sure that one can use partially trained models, i.e. can call `apply/predict` after having stopped training, the instance is in a "good" state, it is serializable, etc
* For every algorithm that has residuals, connect them to TensorBoard via RxCPP
* Work on an algorithm-by-algorithm basis.


#### Optional
Refine the TensorBoard integration even further. Tensorboard permits to visualize also different types of data, more specifically: images, audios and texts. Currently, Shogun supports only scalars and histograms visualization. We would like to know if we could extend the observable/observer code to output also such data from Shogun's algorithms, in a way to being able to show them through Tensorboard. 

### Why this is cool
It makes Shogun so much more applicable to large problems, it improves the workflow of using Shogun.
You will touch a lot of ML code and therefore learn a lot about how all those ML algorithms are implemented.
The RxCPP framework is really cool and fun to play with.

### Useful resources
* Entrance task on testing [iterative algorithms](https://github.com/shogun-toolbox/shogun/issues/3889)
* [progress bar](https://github.com/shogun-toolbox/shogun/blob/develop/src/shogun/base/progress.h)
* [RxCPP](https://github.com/Reactive-Extensions/RxCpp) and its [use in Shogun](https://github.com/shogun-toolbox/shogun/blob/develop/src/shogun/base/SGObject.cpp#L756)
* All the links in the text above