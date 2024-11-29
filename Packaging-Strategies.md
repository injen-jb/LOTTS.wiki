## Libraries content and scope

Time Series libraries often packs many models in order to provide a wide range of capabilities.

While it is apparently desirable from the end-user point of view, it's not really the case, as it comes with some significant drawbacks.

#### Pain points

- Very large libraries, which occupy a lot of space in Python environments or Docker images,

- Large and slow imports, slowing down the end-user experience,

- Unnecessary dependencies, which may not be needed by the end-user for a given problem.

#### Example

The user only wants to use model `SARIMAX` from library `superTS`, but `superTS` also implements Deep Learning models dependent on `PyTorch`, leading to large unnecessary dependencies installs, bloating/polluting `.venv`.

This is particularly problematic for Docker images.

#### Recommendation

We favor lightweight, specialized, libraries.

##### &raquo; Break down large monolithic libraries

Large libraries should be available as a collection of small libraries

``` cmd
pip install superTS[SARIMAX]
pip install superTS[CNN]
pip install superTS[RNN]
```

> This approach, already used by `nixlaverse` with the breakdown of models into more manageable libraries (`statsforecast`, `mlforecast`, `HierarchicalForecast` and `nixtlats`) is a good practice.

##### &raquo; Provide additional models as optional dependencies

``` yaml
[tool.poetry.dependencies]
superTS.model.CNN = {version = "^0.1.0", optional = true}
superTS.model.RNN = {version = "^0.1.0", optional = true}
```

We understand that this approach is more difficult to implement, support, document and maintain, but it would provide a far better and flexible experience to the end-user.

## Wrapping external libraries

Some libraries implement original models, other wrap external libraries. Most do both.

Libraries authors often feel the need to package external libraries in their own library to provide a larger toolkit and a common interface to the end-user.

> This tendency is in itself signaling the fragmentation of the field, as there would no need to do so if a set conventions were defined and followed by all libraries.

#### Pain points

While we recognize the potential value of wrapping external libraries, it also comes with some drawbacks.

- Very large libraries, which occupy a lot of space in Python environments or Docker images.

- Lack of clarity regarding the origin of the model origin. While usually stated in the documentation, this is not always the case.

- Dependencies conflicts. A user may already have an installation of `pmdarima 2.0.4` in its project environment but also wants to use a library X that embeds `pmdarima 2.0.3`, leading to potential dependencies conflicts.

We feel wrapping external libraries is not the way to go.

#### Recommendation

- **Avoid wrapping external libraries** : We favor lightweight libraries that provide original models and/or original implementations.
- **If you do need to wrap external libraries, do it in separate libraries or as optional dependencies.**

## Data pre-processing, post-processing, visualization

Large libraries sometimes provide additional tools for data pre-processing, post-processing, and visualization.

Most often practitioners don't need them, but have no choice than to install them...

*Elaborate, give examples, discuss pain points*

#### Recommendation

- **Don't embed additional tools with the default install** : We favor lightweight libraries that provide core functionalities.
- **Additional tools should be optional install** : `pip install superTS['visualization']`, `pip install superTS['preprocessing']`, etc...


***
Discussions about this topic : [here](https://github.com/injen-jb/LOTTS/discussions/2)