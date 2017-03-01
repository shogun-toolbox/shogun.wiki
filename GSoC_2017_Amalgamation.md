# The Great Amalgamation

### Mentors

* [Sergey](Sergey Lisitsyn)

### Difficulty & Requirements

Medium to hard. It would require good understanding of libraries and different languages. C++ and JavaScript would be important skills.

### Description

The name of this project comes from [amalgmation in the mxnet library](https://github.com/dmlc/mxnet/tree/master/amalgamation), the process of combining whole model into a module with a few to zero dependencies. 

In python this could work like 

```python

import pretrained_model

pretrained_model.apply(features)

```

in JS it could be something even more dynamic

```js

fetch('/model/1').then(...).then(model => model.apply(features));

```

_More description to come._

### Why this is cool

No devops likes to manage dependencies. Making Shogun able to compile models into simple modules that require no deps would be a way into real production systems.