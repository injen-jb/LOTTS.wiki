# Toward a Common Representation of Time Series Operations

This project is an initiative to foster a collaborative dialogue between the editors of open-source Time Series libraries and a diverse group of professionals, including developers, data scientists, data engineers, and forecasters.

The goal of this conversation is to collectively define a *Common Representation of Time Series Operations*, establishing a unified approach for how Time Series data and operations should be handled across the field.

The ultimate objective of this initiative is to establish a set of guidelines and best practices for Time Series libraries and frameworks, 
addressing both their technical architecture and the underlying conceptual framework. 

This includes:

- How these libraries could be better structured, behave, and interface with developers,
- Moving toward a more unified landscape of existing frameworks, making them more accessible and interoperable,
- Providing clear guidance for newcomers to the field, offering them a conceptual foundation inspired by the best practices of existing solutions,
- Simplifying the experience for end-users, including forecasters, solution architects, MLOps engineers, and hobbyists.

This initiative stems from the deep admiration we, as developers, have for the contributors of Time Series libraries (see below), as well as the frustration and challenges we face daily in this fragmented landscape.

> While this is a **lofty goal**, we firmly believe it is achievable, driven by our idealism.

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

Time series is a critical domain within data science that has recently experienced tremendous advancements. These strides have been driven by the availability of remarkable open-source libraries, which continue to introduce innovative algorithms, tools, and models.

This is a fast-evolving and dynamic field, with new ideas and contributions shaping its landscape every day.

### Participants

We aim to engage with the editors of the Time Series open-source libraries community. This includes well-established institutions, startups, academics, and independent contributors.

At this stage, we have shared this document with a select group of editors, informally referred to as the "Big Players," due to their significant impact and influence in the field.

This selection is not intended to exclude others but is instead based on an initial assessment of the current landscape. Our goal is to ensure that early discussions include contributors with substantial experience and reach, providing a strong foundation for broader collaboration as the initiative evolves.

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

Within the open-source time series community, there is often a perceived distinction between business-oriented editors and contributors driven by idealistic motivations.

We respect and value both approaches, recognizing that each brings unique perspectives and strengths to the table. 

> Our hope is that this distinction, whether real or perceived, will not hinder the productivity or inclusiveness of this important conversation.

#### Note about grudges, personal feuds and entrenched opinions

We aim to create a rational, civil, and respectful environment for discussion. This conversation may involve exchanges between editors who, as competitors and rivals, may have differing perspectives or personal histories.

> We sincerely hope (yes, our idealism is showing!) that these dynamics will not obstruct the productive and collaborative nature of this dialogue.

### Governance and moderation

This conversation has been initiated by the founding contributors, who are passionate about the goals of this initiative. However, we openly acknowledge that we lack the expertise necessary to effectively shape, facilitate, moderate, or guide this discussion to its full potential.

As initiators, our primary role is to spark this endeavor and invite broader participation.

To ensure the conversation remains productive and aligned with its objectives, we kindly seek assistance from the community. 

Specifically, we are looking for a consensus-driven, respected, and non-divisive figure to take on the role of facilitator.

This individual could be:

- A member of the "Big Players" group, broadly accepted by the community,
- Someone external with the experience, skills, and mindset to guide this discussion effectively.

One example of such a figure might be Yann Lechelle (.probabl:), though this is merely a suggestion and subject to community discussion and approval.

> We are fully open to suggestions and look forward to identifying the best person to fulfill this critical role.

### Contributors stance and principles

As contributors, we approach this conversation with editors guided by the following principles:

- **Humility** : We recognize and deeply respect the expertise of editors. You create remarkable libraries, implement complex models, and devote significant effort to documentation. Your work is widely acknowledged and appreciated. Our goal is to learn from your expertise and engage with humility.

- **Respect and Constructive Intent** : Our contributions are in no way intended as criticism of your libraries. We aim to approach this dialogue with respect and a focus on being constructive and well-mannered.

- **Personal Perspectives** : Our inputs are shaped by our individual experiences and perceptions. We do not claim to represent the entire community of end-users of time series open-source libraries.

- **Idealism and Realism** : This initiative seeks to balance both idealistic aspirations and pragmatic perspectives, recognizing the value of each in driving meaningful progress.

- **Openness to Learning** : Some of our ideas may seem naive or overly simplistic given your expertise. We embrace this as part of the process and remain open to feedback and growth.

- **Maintaining Civility** : We are committed to fostering a civil, polite, and productive conversation, regardless of personal differences or competitive dynamics.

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

There is little debate that `scikit-learn` is one of the most popular and influential Python libraries in data science.

Its success extends far beyond its intrinsic functional capabilities, and can be attributed to several key factors:

- **Pattern-Oriented Design:** It introduced and popularized the `Model()`, `fit()`, `predict()` API pattern.
- **Consistency:** Every model in the library adheres to the same API, ensuring familiarity and predictability.
- **Unified Data Representation:** It uses a common data format (numpy arrays, pandas df, polars df) for consistency.
- **Common Semantics:** Variables, parameters, and model structures follow consistent, understandable semantics.
- **Intuitive Organization:** The library is well-structured, with self-explanatory namespaces and naming schemes.
- **Exemplary Documentation:** Scikit-learn's documentation extends beyond just the API, offering clarity and guidance at every level.
- **So Well-Designed That Documentation Becomes Superfluous:** The design is so intuitive that, for most users, the documentation often becomes a helpful but secondary resource.

While `scikit-learn` was not the first in the field, it benefited from being created by a small, focused group of passionate and innovative developers. 

> This enabled a high level of consistency and a seamless, cohesive end-user experience.

We believe there are important lessons to be learned here.

**We believe that this same level of consistency and cohesive end-user experience is achievable within the Time Series domain, 
not only within the boundaries of individual organizations, but across the entire ecosystem.**


## Problem statement

Time series libraries are the product of incredible efforts by passionate and talented developers from diverse backgrounds, expertise, and goals. These contributions have driven innovation and creativity in the field.

However, as developers ourselves, we understand that personal design preferences, technical perspectives, and coding styles can lead to inconsistencies.

> This has resulted in a **highly fragmented landscape**, characterized by a lack of common standards for APIs, data structures, model specifications, parameter semantics, and more.

This fragmentation poses significant challenges for end-users, including:

- **Loss of Productivity and Frustration:** Navigating within a fragmented landscape of libraries creates unnecessary complexity.
- **Technical Barriers:** Adapting developments from one library to another often involves significant rework.
- **Heterogeneous Learning Curves:** Each library's unique design and conventions impose steep and inconsistent learning demands.
- **Challenges in Complex Scenarios:** Cross-library and multi-model use cases require additional effort to bridge gaps.
- **Difficulties in Advanced Industrialization:** Tasks like containerization, deployment, and scaling become cumbersome in a fragmented ecosystem.

These issues create unnecessary friction for forecasters, solution architects, MLOps engineers, and hobbyists alike.

This initiative seeks to address these challenges by fostering a common approach to time series operations.

By promoting collaboration among library developers and practitioners, we aim to create a more cohesive and unified experience for all, unlocking new possibilities for productivity and innovation.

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

- Dependencies conflicts. A user may already have an installation of `pmdarima 2.0.4` in its project environment but also wants to use a library X that embeds `pmdarima 2.0.3`, leading to potential dependencies conflicts.

We feel wrapping external libraries is not the way to go.

#### Recommendation

- **Avoid wrapping external libraries** : We favor lightweight libraries that provide original models and/or original implementations.
- **If you do need to wrap external libraries, do it in separate libraries or as optional dependencies.**

### 5. Data preprocessing, postprocessing, visualization

Large libraries sometimes provide additional tools for data preprocessing, postprocessing, and visualization.

Most often practitioners


### Coding style diversity

Todo

## Common Representation of Time Series Operations

A common representation of Time Series Operations is a set of recommendations and best practices that can be shared across all libraries.

All subsequent section should be separate documents for readability.

### Tentative definition

Todo

### Current state

Fragmentation of APIs, data, models, parameters, etc

### Goals

#### Promoting Interoperability

By establishing a common representation of time series operations, the project can help ensure that tools and libraries work seamlessly together.
Encourage library editors to adopt shared data models, APIs, and operational conventions.

#### Guiding New Developments

For new entrants in the time series domain, a shared framework or guidelines would provide a clear path to designing efficient, user-friendly tools.
This helps avoid re-inventing the wheel and focuses innovation on advancing the field rather than solving the same basic problems repeatedly.

#### Enhancing Accessibility

A unified set of standards or guidelines would simplify the user experience, whether for developers, data scientists, or MLOps professionals.
Libraries could present a consistent interface, lowering the learning curve for new users.

#### Creating a Collaborative Ecosystem

By bringing together editors, developers, and end-users, the initiative fosters a collaborative spirit.
It's an opportunity to share best practices, identify common pain points, and collectively chart the future of time series tools.


### Desired Final State and Steps to Achieve It

#### Level 0: Loose Guidelines and Best Practices

- Develop a set of recommendations and best practices for designing time series libraries and frameworks.
- These guidelines should serve as a foundation for more formalized structures in later levels, providing initial direction without enforcing strict constraints.

#### Level 1: Common Interface and Data Standards

- Define a unified API design, similar to scikit-learn (e.g., model(), fit(), predict()), that libraries can adhere to for consistency.
- Establish a shared data representation format for time series and schemas for key elements like models, parameters, and hyper-parameters.
- This stage will standardize how users interact with different tools, making the ecosystem more predictable and easier to navigate.

#### Level 2: Development of Generic Libraries

- Launch a collaborative effort involving the community, including library editors, to create foundational libraries such as:
  - universalTS.core: Base classes and MixIns for time series operations.
  - universalTS.model: Common abstractions for model representation.
  - universalTS.data: Standards for data representation and manipulation.
- These libraries will enforce commonality and interoperability but contain no specific implementations, allowing flexibility for library developers.

#### Level 3: Refactoring Existing Libraries

- Encourage the community to adapt existing libraries to the common interface, data representation, and base libraries.
- This step is crucial for achieving practical interoperability and demonstrating the benefits of the unified standards.

#### Level 4: Establishment of a Governing Body

- Form a governing organization to maintain and evolve the common interface, data representation, and foundational libraries.
- This body will oversee versioning, ensure alignment with community needs, and mediate contributions from stakeholders.

#### Key Considerations

- **Incremental Adoption:** Each level builds upon the previous one, encouraging gradual adoption and minimizing disruption for library editors and end-users.

- **Community Engagement:** Involving library developers, contributors, and end-users at every stage ensures buy-in and relevance.

- **Sustainability:** The governing body (Level 4) is essential for long-term success, ensuring that standards evolve with the field while avoiding fragmentation.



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

### Engage Key Stakeholders

Identify influential library editors, framework creators, and practitioners in the time series domain.

### Define the Scope of “Common Representation”

Develop a shared understanding of what a "common representation of time series operations" entails.
Outline the scope: Does it include data structures, APIs, operation pipelines, or all of the above?

### Publish Draft Guidelines

Create a working document that outlines preliminary guidelines for discussion and feedback.
Share examples from existing frameworks to illustrate what works well and where improvements could be made.

### Iterate Through Community Feedback

Host regular discussions, collect feedback, and refine the guidelines.
Leverage open-source principles to ensure the initiative remains collaborative and inclusive.
Showcase Use Cases

Demonstrate the value of a unified approach with real-world examples or prototypes that integrate existing libraries based on the common guidelines.


## Contributors

<span style="color:red">=> **AT THIS STAGE CONTRIBUTORS ARE HYPOTHETICAL !**</span>

Contributors to this initiative come from various background, culture, language, and experience.

### Alexandre Warembourg -> He is in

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
