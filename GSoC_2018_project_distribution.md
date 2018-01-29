# Distributing Shogun

Installing Shogun is not the easiest task from source. Hence, we have started to add support for binary distribution of Shogun. Currently there are two ways to get on hold of libshogun, the C++ API and the Python interface:
 * [Shogun PPA](https://launchpad.net/~shogun-toolbox)
 * [Conda](https://anaconda.org/conda-forge/shogun)

This is not even covering half of the distributions and interfaces that Shogun supports. The aim of the project would be to extend the supported packaging frameworks and integrate with them.

### Mentors
 * [Viktor](Viktor%20Gal) (github: [vigsterkr](https://github.com/vigsterkr), IRC: wiking)

### Difficulty & Requirements
**Medium.** 

You need know
 * various packaging methods (deb, npm, jar, pypi etc.)
 * basic DevOps skills
 * basic buildbot knowledge

### Description
As mentioned we currently only support binary packages for the C++ and Python API, that barely covers the most use-cases. 

We would like to be able to integrate with all the language specific packing systems, that would allow various users of Shogun to quickly install the library and use it out of box. 

Namely, we would like to integrate with the following packaging systems---the list is in priority order:
 * Maven and JigSaw for Java/JVM
 * PyPi for Python
 * CRAN for R
 * WebAssembly for JavaScript
 * NuGet for MS Windows and C#
 * RubyGems
 * NPM for JavaScript

Ideally by the end of the GSoC project there would be integration with all of these packaging framework as well as integrating it into our release pipeline (done in buildbot) so the new releases would automatically roll out everywhere.
