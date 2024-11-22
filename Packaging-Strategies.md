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
pip install superTS.SARIMAX
pip install superTS.CNN
pip install superTS.RNN
```

> This approach, already used by `nixlaverse` with the breakdown of models into more manageable libraries (`statsforecast`, `mlforecast`, `HierarchicalForecast` and `nixtlats`) is a good practice.

##### &raquo; Provide additional models as optional dependencies

``` yaml
[tool.poetry.dependencies]
superTS.model.CNN = {version = "^0.1.0", optional = true}
superTS.model.RNN = {version = "^0.1.0", optional = true}
```

We understand that this approach is more difficult to implement, support, document and maintain, but it would provide a far better and flexible experience to the end-user.




***
Discussions about this topic : [here](https://github.com/injen-jb/LOTTS/discussions/2)



***
Discussions about this topic : [here](https://github.com/injen-jb/LOTTS/discussions/2)