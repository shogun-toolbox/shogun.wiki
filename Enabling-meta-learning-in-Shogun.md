## Aim

## Introduction

This page contains the logs of things that have been and will be worked on to enable meta learning in Shogun (collaboration with the [ATI](https://www.turing.ac.uk)).

## Blog posts:
* [Introduction to project](https://gf712.github.io/shogun/enable_meta_learning/intro.html)
* [Extending C++ with SWIG](https://gf712.github.io/shogun/enable_meta_learning/intro_to_swig.html)
* [Type agnostic Python getters](https://gf712.github.io/shogun/enable_meta_learning/extend_python_getters.html)

## PRs:

### First part:
Update the Shogun codebase to use a single method to register parameters that can then be observed using the Reactive model.
* Refactor [AnyParameter.h](https://github.com/shogun-toolbox/shogun/blob/develop/src/shogun/base/AnyParameter.h) to have a clean differentiation between model parameters (weights, bias,...), hyperparameters (k in KMeans, regularisation parameters,...) and gradient parameters ([#4412](/shogun-toolbox/shogun/pull/4412)).
* Refactor SGObject to add all parameters with the new API ([#4417](/shogun-toolbox/shogun/pull/4417))

### Second part:
Now that we have a clean interface to add parameters we can start working on the parameter registration.

* `observe` parameters using SGObject (this will allow the user to filter specific parameters, i.e. write out just model parameters, such as weights, or keep track hyper parameters during a grid search

* Write a custom function to cast Any to its original type. This will allow us simplify the API to write out Any with a logger. [#4426](https://github.com/shogun-toolbox/shogun/pull/4426)
  * Currently we use macros to do this casting, which works well, but is verbose and macros can be difficult to debug.
  * Instead of macros we will use lambdas, using the C++14 standard (generic lambdas and capture variable references). All the messy details can now be hidden away!

Macro version:
```
#define CHECK_TYPE(type)                                                       \
	else if (                                                              \
	    value.first.get_value().type_info().hash_code() ==                 \
	    typeid(type).hash_code())                                          \
	{                                                                      \
		summaryValue->set_simple_value(                                \
		    any_cast<type>(value.first.get_value()));                  \
	}
if (value.first.get_value().type_info().hash_code() ==
	    typeid(int8_t).hash_code())
	{
		summaryValue->set_simple_value(
		    any_cast<int8_t>(value.first.get_value()));
	}
	CHECK_TYPE(uint8_t)
	CHECK_TYPE(int16_t)
	CHECK_TYPE(uint16_t)

[and so on...]

	CHECK_TYPE(char)
	else
	{
		SG_ERROR(
		    "Unsupported type %s", value.first.get_value().type_info().name());
	}

```  
Lambda version:
```
auto write_summary = [&summaryValue=summaryValue, &value](auto type) {
    summaryValue->set_simple_value(
        any_cast<decltype(type)>(value.first.get_value()));
};
sg_for_each_type(value.first.get_value(), sg_all_types, write_summary);
```

### Third part
Type agnostic getters for Python interface and rework focused on Python API
- Different getters for different types are impractical in a scripting language like Python. This was addressed in [4441](shogun-toolbox/shogun/pull/4441), and will enable us to easily access model parameters. This will facilitate exposing shogun to OpenML. These changes rely on the Python C-API, meaning that this is a Python only feature, but in theory this should be possible to implement in other weakly dynamic typed languages.
- In addition to this, factories can now be instantiated with **kwargs, giving the shogun Python API a more pythonic feel [4468](shogun-toolbox/shogun/pull/4468) and [4470](shogun-toolbox/shogun/pull/4470)
