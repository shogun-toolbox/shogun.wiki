# SWIG interfaces: Matlab, Javascript, clean-ups

Shogun's maybe biggest strength is that it supports a wide range of interfacing languages. This project is about polishing the interfaces, and extending them. In addition, we will clean up the testing framework.

### Mentors
 * [Fernadno](Fernando%20J.%20Iglesias%20Garc%C3%ADa) (github: [iglesias](https://github.com/iglesias), IRC: iglesias)
 * [Viktor Gal](http://maeth.com/) (github: [vigsterkr](https://github.com/vigsterkr), IRC: wiking)

### Difficulty & Requirements
Medium.

You need to know about
 * SWIG
 * Matlab
 * Shogun's modular interface framework
 * Shogun's meta example / testing framework
 * Cmake
 * javascript, Matlab

### Description
This project is about adding interfaces that Shogun offers. We want to focus on two extremely important ones: Matlab and javascript. The former is used heavily by the scientific community (in which Shogun has its roots) while the latter is very interesting for commercial applications of Shogun.


### Details
Shogun over the years changed its face: we first only had static interfaces. Those are hand-crafted and every new algorithm needs to be added by hand. This is cumbersome and leads to many parts not being visible from outside C++. Then the world became a better place and we started using SWIG. SWIG allows to automatically generate interfaces to a large range of target languages *automatically*. Every class added to Shogun is exposed to all languages with adding one line to the interface file. Magic.

Adding interfaces means writing typemaps for each added langauge. Those are C code that maps memory representations of the target language to those of Shogun. Since there are many existing typemaps that can be used for inspiration, this should not be too hard. 

Next, we need to extend the meta example generation system to include the new languages. This requires reading the existing Python code, and extend where needed. 

Finally, all new languages should be added to the cmake build and test system, which requires adapting existing codes.

### Waypoints and initial work
For each langauge:
 * Build working proof of concept with minimal (or nop) typemaps (see [here](https://github.com/shogun-toolbox/shogun/tree/feature/javascript)  and [here](https://twitter.com/vikgl/status/760319195309543424) for javascript)
 * Integrate into build
 * Extend typemaps to cover all cases
 * Integrate meta examples, cookbook, test suite
 * Make sure integration tests (=all interfaces produce the same results) pass (i.e. your typemaps work correctly)

In addition, we would live to fix some of the issues with SWIG and the meta examples. Consider those entrance tasks
 * https://github.com/shogun-toolbox/shogun/labels/meta%20examples
 * https://github.com/shogun-toolbox/shogun/labels/SWIG

### Why this is cool
Everyone wants Matlab and javascript interfaces, you will be a star!
You will learn a lot about SWIG (which is *amazing*), software testing, and internals of Shogun's biggest strength of automagic interfacing to all languages.

### Useful resources
 * [SWIG](http://www.swig.org/)
 * SWIG and Matlab example https://github.com/CoolProp/CoolProp/blob/master/CMakeLists.txt and http://coolprop.sourceforge.net/coolprop/wrappers/MATLAB/index.html#matlab
 * Project that uses SWIG and Matlab http://stir.sourceforge.net/
 * [Shogun Cookbook](http://shogun.ml/examples)
 * [Shogun meta examples](https://github.com/shogun-toolbox/shogun/tree/develop/examples/meta)

github issues (partly outdated)
 * https://github.com/shogun-toolbox/shogun/issues/2592
 * https://github.com/shogun-toolbox/shogun/issues/2584