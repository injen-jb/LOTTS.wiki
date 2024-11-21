# Toward a Common Representation of Time Series Operations.

This project is an initiative to engage a conversation between libraries editors in the Time Series open-source field and a set of professional developers, data scientists, data engineers, forecasters.

The purpose of this conversation is to collectively reason about a *Common Representation of Time Series Operations*.

The end goal of this endeavour is to devise a common set of guidelines for Time Series Libraries and Frameworks:

- How these libraries should be structured, behave, and present themselves to developers,
- Move towards a more unified landscape of existing Frameworks, making them more accessible and interoperable,
- Provide some strong guidance for new entrants in this field, giving them a conceptual skeleton inspired from the best existing Frameworks,
- Ease the life of end-users : forecasters, solution architects, MLOPs, hobbyists.

This is a **lofty goal**, but as idealists we believe it is feasible.

This efforts comes from the admiration we developers have for the Time Series Libraries contributors (see below) and from some frustration and difficulties we encounter on a daily basis.

***

Project name: LOTTS, for *Lord Of The Time Series* (One framework specification to rule them all :sunglasses: !) 

*Document status:* first draft, in progress

**Table of Content**

- Introduction
- An inspiring success story
- Problem statement
- Common Representation of Time Series Operations
- Propositions
- Desired final state
- Roadmap
- Contributors

## Introduction

Time Series is an important field in data science which have recently known tremendous progress thanks to the availability amazing open source libraries, implementing new algorithms, new ideas, new tools and new models.

This is a fast moving, dynamic field.

### Participants

We would like to engage with the editors of the Time Series open-source libraries community. This include well established institutions, startups, academics and individuals.

At this stage <del>we shared</del> this document with a small group of editors, which we call among us the *&laquo; Big Boys &raquo;*, because they have a strong impact and influence in the field.

This selection is not based on any other criteria, but rather on the observation of the current state of the field.

In no order of preference :

- [NixtlaVerse](https://www.nixtla.io/) : Max Mergenthaler, José Morales, AzulGarza
- [Darts by Unit8](https://unit8.com/fr/darts-fr/) : Julien Herzen
- [sktime](https://www.sktime.net/) : Franz Király
- [statsmodels](<https://www.statsmodels.org/>) : Josef Perktold
- [Skforecast](https://skforecast.org/) : Joaquín Amat Rodrigo, Javier Escobar Ortiz
- [Amazon GluonTS](<https://ts.gluon.ai/stable/>)
- [Facebook prophet](https://facebook.github.io/prophet/) : Sean J. Taylor, Ben Letham, Cuong Duong
- [AutoGluon](https://auto.gluon.ai/)
- [PyOd](https://pyod.readthedocs.io/) : Dr. Yue Zhao
- other should be considered

Not directly Time Series libraries, but obviously contributing to the Time Series field in a way or another:

- [.probabl: / scikit-learn](https://tsfresh.readthedocs.io/en/latest/) : Yann Lechelle, Gael Varoquaux, Guillaume Lemaitre
- [DMLC XGBoost](https://tsfresh.readthedocs.io/en/latest/) : Tianqi Chen, Hyunsu Cho
- [Microsoft LightGBM](https://tsfresh.readthedocs.io/en/latest/)

<span style="color:red">=> **AT THIS STAGE NO ONE HAS BEEN CONTACTED YET !**</span>

#### Distinction between business oriented editors and others

While the conversation is about open source Time Series libraries editors, a distinction is sometime made between business oriented editors and more idealistic contributors.

> We respect both approaches and hope this real or perceived division won't make this conversation unproductive.

#### Note about grudges, personal feuds and entrenched opinions

We want to establish a rational, civil and polite workspace. This conversation may include exchanges between editors, which are also competitors and may, or may not, appreciate each other.

> We hope<sup>(idealism!)</sup> this won't obstruct the conversation...

### Governance and moderation

This conversation is initiated by the *founding contributors* but, unfortunately, none of them have the required skills to shape, facilitate, moderate or guide this conversation towards its goals.

They first come as *initiators* of this endeavour.

We kindly ask for assistance from the community to help us make this conversation productive.

We then are looking for a *consensual, respected, non divisive* figure that could fullfil that role.

That could someone of the following :

- A member of the *Big Boys* group, accepted by all,
- Someone external with the experience, skills and mindset to facilitate this conversation.

An example of such figure could be **Yann Lechelle (.probabl:)**; *subject to discussion and consensual approval*.

We are open to suggestions !

### Contributors stance and principles

We contributors desire to engage this conversation with editors based on common sense principles:

- **Humility** : We know that, almost by definition, editors are smarter and better coders than us. You design amazing libraries, implement complex models and spend hours documenting them; your craft is recognized, respected and highly appreciated. We want to be humble and learn from you.

- **Respect and good behavior** : Our contributions are not *AT ALL* intended to be a criticism of your libraries. We want to be constructive and well behaved.

- **Opinions** : Our contributions are sometimes based on our personal perceptions and experiences. We do not pretend to be representative of the whole Time Series open-source libraries end-users community.

- **Idealism** : Some of our views are highly idealistic, other are more realistic. We want this initiative to express both kind of perspectives.

- **Naivete** : While being intensive practitioners some of our ideas may be considered naive or even dumb, we choose to be open-minded and open to new ideas.

- **Grudges, personal feuds** : We seek to establish a civil and polite conversation.

### Scope

Time Series Operations are diverse and cover a wide range of domains. This includes:

- Forecasting,
- Classification,
- Anomaly detection,
- Segmentation,
- Clustering,
- and other...

Most of what we are going to talk about here is about *forecasting*, but is naturally applicable to other domains.

## An inspiring success story

It is undebatable that `scikit-learn` is one of the most popular and influential Python libraries in data science.

Its success and influence goes far beyond its intrinsic functional qualities.

It can be traced back to the following factors:

- Pattern oriented: implemented and popularized the the Model(), fit(), predict() API pattern,
- Consistency: every model adheres to the same API,
- A common data representation as numpy arrays,
- A common semantics for variables, parameters, etc,
- Self explanatory namespaces, library organization and naming schemes,
- Stellar documentation, going far beyond the API itself,
- So well designed that documentation is most of the time, superfluous.

`scikit-learn` was not the first in the field, but was lucky enough to be devised within the confines of a small group of passionate and innovative developers, ensuring a very high level of consistency and cohesive end-user experience.

We believe something can be learned here.

**We believe this level of consistency and end-user experience can be achieved in the Time Series field, not just within the confines of a single organization, but across the whole ecosystem.**

## Problem statement

Time Series libraries results from the efforts of amazing, passionate and diverse developers. They all come with different backgrounds, expertise, experiences and goals.

As developers ourselves, we recognize the fact that we all have our own design preferences, technical perspectives and coding styles.

However, this results in a *highly fragmented landscape* characterized by a lack of common representations for APIs, data structures, models specifications, parameters semantics, and so on.

This fragmentation is highly detrimental for end-users:

- Loss of productivity, frustration,
- Hard and unnecessary technical challenges,
- Lots of works to adapt our developments in the context of one library to others,
- Heterogeneous learning curves,
- Difficulties in complex scenarios,
- Difficulties in cross-library and multi-models use cases,
- Difficulties in advanced industrialization use cases (dockerization, etc),

This initiative is an attempt to find a common approach to theses issues and provide a more cohesive and unified experience for practitioners.

In the next sections, we will outline some of the issues we face daily.

### 1. Packaging Strategies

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

### 2. API design fragmentation

Todo

All forecast models  across libraries should have the same API, ideally inherited from a common base class, interface or MixIn.

**Model() initailization, with serializable constructor parameters**

``` python
model_params = {
    'order': (1, 1, 1),
    'seasonal_order': (1, 1, 1, 12),
    'trend': 'c',
    'd': 1,
    'm': 12
}
model = Model(**model_params)
```

**fit() and predict() methods**

Todo => elaborate all this

### 3. Data representation fragmentation

Todo

This is a very important topic and very hard.

Should cover all the flavors of data structures used in Time Series. In particular :

- univariate,
- multivariate,
- hierarchical,
- hierarchical univariate,
- hierarchical multivariate,
- panel,
- panel univariate,
- panel multivariate

### 4. Wrapping external libraries

Some libraries implement original models, other wrap external libraries. Most do both.

Libraries authors often feel the need to package external libraries in their own library to provide a larger toolkit and a common interface to the end-user.

> This tendency is in itself signaling the fragmentation of the field, as there would no need to do so if a set conventions were defined and followed by all libraries.

#### Pain points

While we recognize the potential value of wrapping external libraries, it also comes with some drawbacks.

- Very large libraries, which occupy a lot of space in Python environments or Docker images.

- Lack of clarity regarding the origin of the model origin. While usually stated in the documentation, this is not always the case.

- Dependencies conflicts. A user may already have an installation of `pmdarima 2.0.4` in its project environment but also wants to use a library X that embeds `pmdarima 2.0.3`, leading unsolvable to a conflict.

We feel wrapping external libraries is not the way to go.

#### Recommendation

- **Avoid wrapping external libraries** : We favor lightweight libraries that provide original models and/or original implementations.
- **If you do need to wrap external libraries, do it in separate libraries or as optional dependencies.**

### Coding style diversity

Todo

## Common Representation of Time Series Operations

A common representation of Time Series Operations is a set of recommendations and best practices that can be shared across all libraries.

All subsequent section should be separate documents for readability.

### Tentative definition

Todo

### Current state

Fragmentation of APIs, data, models, parameters, etc

### Desired final state

1. Level 0 : A set of loose guidelines, recommendations and best practices to design Time Series libraries and frameworks.

2. Level 1 : Design a common interface for APIs, ala `scikit-learn` (model(), fit, predict, etc), a common data representation format, a common set of schemas representing models, parameters, hyper-parameters, etc.

3. Level 2 : Community effort - including editors - to develop a set of generic libraries used by all for : base classes, MixIn, enforcing commonality. Like `universalTS.core`,  `universalTS.model`, `universalTS.data`, `universalTS.data`, containing just base classes and MixIns. No implementations.

4. Level 3 : Refactoring of existing libraries to use the common interface and data representation.

5. Level 4 : Establish a governing body for maintaining the common interface and data representation libraries.

## Propositions

Todo

### Packaging

Todo

### Naming conventions

Todo

### Library design

Todo

Use namespaces with a common and logical structure

``` python
library.forecasting.model.SARIMAX
library.forecasting.model.CNN
library.classification.model.XX
library.detection.model.XX
library.segmentation.model.XX
```	

`library`.`domain`.`model`.`Class`

#### Structure and Namespaces

Todo

#### Optional Dependencies

Todo

#### Monoliths

Todo

### API design convention

Todo

#### Coding style

Todo

#### Models

Todo

#### Parameters

Parameters structure, naming and representation, clear defaults, etc

Use type hints, do not use `**kwargs` or complex object in models constructors or in methods parameters.

Share  common and consistent semantics for parameters names.

Examples:

- the prediction horizon should always and everywhere be called `h`, not `horizon` or `prediction_horizon`, etc...
- avoid acronyms like `p` for `period`, `s` for `seasonal_order`, use clear consistent and self-explanatory parameter names.

### Hyper-parameters optimization

ConfigSpace structure and representation, hyper-parameter basic presets, etc

Todo

### AutoML, Auto Models

Todo

### Data representation

Todo

### Logging

Todo

Prevent backends to pollute the logs (PyTorch, PyTorch Lightning, Stan, etc) and the console, this a common pain point.

### Metadata

Add metadata to models as JSON files, sharing a common schema, accessible through the API.

``` python
pprint(model.metadata())
pprint(model.parameters.metadata())
pprint(model.hyper_parameters.metadata())
```

This avoids navigating to the documentation all the time to get this info.

### Operations

Dockerization

- split libraries in smaller ones for lightweight docker images
- add example of docker files into the library, providing insights for bases images (alpine, ubuntu, etc)
- provide prebuilt images

### Documentation

Adopt a common structure for the documentation.

This is almost the case thought...

#### Docstrings

Format your docstrings properly and systematically, ideally choosing a shared style (Google docstrings, Numpy docstrings, etc).

#### Downloads

Systematically provide a downloadable version of the library documentation as a zipped archive of markdown files. We use them to feed LLM + RAG assisted local knowledge bases !

## Roadmap

Find a benevolent dictator who will shape this conversation.
Engage with editors and make it happen !

## Contributors

<span style="color:red">=> **AT THIS STAGE CONTRIBUTORS ARE HYPOTHETICAL !**</span>

Contributors to this initiative come from various background, culture, language, and experience.

### Alexandre Warembourg -> He is in !

Lorem ipsum dolor sit amet...

- Years in the field :
- Main point of interest :
- Company :

### Julien Borrel

Lorem ipsum dolor sit amet...

- Years in the field :
- Main point of interest :
- Company :

### Marco Cerlani -> Ask him

Lorem ipsum dolor sit amet...

- Years in the field :
- Main point of interest :
- Company :

### Jack Rodenberg -> Ask him

Lorem ipsum dolor sit amet...

- Years in the field :
- Main point of interest :
- Company :
