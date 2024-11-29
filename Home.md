# Toward a Common Representation of Time Series Operations

This project is an initiative to foster a collaborative dialogue between the editors of open-source Time Series libraries and a diverse [group of professionals](#contributors), including developers, data scientists, data engineers, academics, professors, researchers, consultants and forecasters.

The [goal of this conversation](#goals) is to collectively define a *Common Representation of Time Series Operations*, establishing a unified approach for how Time Series data and operations should (ideally) or could (realistically) be handled across the field.

The ultimate objective of this initiative is to establish a set of guidelines and best practices for Time Series libraries and frameworks, 
addressing both their technical architecture and the underlying conceptual framework. 

This includes:

- How these libraries could be better structured, behave, and interface with developers,
- Moving toward a more unified landscape of existing frameworks, making them more accessible and interoperable,
- Providing clear guidance for newcomers to the field, offering them a conceptual foundation inspired by the best practices of existing solutions,
- Simplifying the experience for end-users, including developers, solution architects, MLOps engineers, and forecasters.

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

At this stage, ~~we have shared~~ this document with a select group of editors, informally referred to as the "Big Players," due to their significant impact and influence in the field.

This selection is not intended to exclude others but is instead based on an initial assessment of the current landscape. Our goal is to ensure that early discussions include contributors with substantial experience and reach, providing a strong foundation for broader collaboration as the initiative evolves.

In no order of preference :

*Sorry in advance if we missed some authors and contribs...*

- [NixtlaVerse](https://www.nixtla.io/) : Max Mergenthaler, José Morales, AzulGarza, Marco Peixeiro
- [Darts by Unit8](https://unit8.com/fr/darts-fr/) : Julien Herzen
- [sktime](https://www.sktime.net/) : Franz Király
- [statsmodels](https://www.statsmodels.org/) : Josef Perktold
- [Skforecast](https://skforecast.org/) : Joaquín Amat Rodrigo, Javier Escobar Ortiz
- [Functime](https://docs.functime.ai/) : Chris Lo
- [Linkedin Greykite](https://github.com/linkedin/greykite) : Albert Chen
- [Facebook Research Kats](https://facebookresearch.github.io/Kats/) : Xiaodong Jiang
- [Uber Orbit-ML](https://github.com/uber/orbit) : Edwin Ng, Zhishi Wang, Huigang Chen, Steve Yang, Slawek Smyl
- [Amazon GluonTS](https://ts.gluon.ai/stable/) : Boris Oreshkin
- [PyTorch Forecasting](https://github.com/sktime/pytorch-forecasting) : Jan Beitner (effort now @sktime)
- [TSAI](https://github.com/timeseriesAI/tsai) : Ignacio Oguiza
- [Salesforce Merlion](https://github.com/salesforce/Merlion) : Aadyot Bhatnagar
- [Microsoft FLAML](https://github.com/microsoft/FLAML) : Chi Wang
- [Facebook prophet](https://facebook.github.io/prophet/) : Sean J. Taylor, Ben Letham, Cuong Duong
- [AutoGluon](https://auto.gluon.ai/) : Nick Erickson, Oleksandr Shchur
- [PyOd](https://pyod.readthedocs.io/) : Dr. Yue Zhao
- other should be considered *(note : this selection is too much focused on forecasting*)

Not directly Time Series libraries, but very often present in the practitioners tool belt:

- [.probabl: / scikit-learn](https://tsfresh.readthedocs.io/en/latest/) : Yann Lechelle, Gael Varoquaux, Guillaume Lemaitre
- [DMLC XGBoost](https://tsfresh.readthedocs.io/en/latest/) : Tianqi Chen, Hyunsu Cho
- [Microsoft LightGBM](https://tsfresh.readthedocs.io/en/latest/), [Stanford ML Group Ngboost](https://github.com/stanfordmlgroup/ngboost), [catboost.ai](https://catboost.ai/), [Google YDF](https://ydf.readthedocs.io/en/stable/),...
- **And obviously** : Pandas, Polars, matplotlib, Numpy, Scipy, Plotly, PyMC3, Mapie, Shap,...
- *note to contribs : extend this list with other toolkits of interest, like causal, feature selection/generation, model supervision, etc*

🔥 For a more complete approach people from the Foundational Models community should be invited to join the conversation. However not directly facing the end-user, the models they provide and their new ideas should be brought to the table:

*In no particular order*

- [Salesforce Moirai](https://www.salesforce.com/blog/moirai/)
- [AWS Chronos](https://www.amazon.science/code-and-datasets/chronos-learning-the-language-of-time-series)
- [Microsoft, Nixtla TimeGPT-1](https://docs.nixtla.io/)
- [Google Research TimesFM](https://github.com/google-research/timesfm)
- [IBM TinyTimeMixer](https://www.ibm.com/blog/time-series-forecasting/)
- [TimeLlama](https://github.com/chenhan97/TimeLlama)
- [Moment](https://moment-timeseries-foundation-model.github.io/)
- and obviously [Hugging Face](https://huggingface.co/docs/transformers/model_doc/time_series_transformer) for model registry + encoder-decoder
- *Contribs : complete this list !*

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
- Causal inference, discovery,
- and other...

Theses fundamental tasks are often coordinated with pre and/or post operations:

- Exploratory data analysis,
- Feature engineering (generation, selection),
- Conformalization, hierarchical reconciliation,
- Model selection, ensembling,
- Model explainability,
- Model observation and monitoring,
- Data visualization,
- and more...

Most of what we are going to talk about here is about *forecasting* with Python OSS libraries, but is naturally applicable to other domains or languages (ex : `R`, though most of our preliminary study was done for Python libs and frameworks).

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


## Common Representation of Time Series Operations

A common representation of Time Series Operations is a set of recommendations and best practices that can be shared across all libraries.

All subsequent section should be separate documents for readability.

### Tentative definition

Todo

### Current state

Todo

Fragmentation of APIs, data, models, parameters, etc

Develop, elaborate, detail issues

### Goals

#### Promoting Interoperability

By establishing a common representation of time series operations, the project can help ensure that tools and libraries work seamlessly together.
Encourage library editors to adopt shared data models, APIs, and operational conventions.

#### Guiding New Developments

For new entrants in the time series domain, a shared framework or guidelines would provide a clear path to designing efficient, user-friendly tools.
This helps avoid re-inventing the wheel and focuses innovation on advancing the field rather than solving the same basic problems repeatedly. Ex : predefined `cookiecutter` templates to start new libraries or frameworks.

#### Enhancing Accessibility

A unified set of standards or guidelines would simplify the user experience, whether for developers, data scientists, or MLOps professionals.
Libraries could present a consistent interface, lowering the learning curve for new users.

#### Creating a Collaborative Ecosystem

By bringing together editors, developers, and end-users, the initiative fosters a collaborative spirit.
It's an opportunity to share best practices, identify common pain points, and collectively chart the future of time series tools.

### Desired Final State and Steps to Achieve It

#### Level 0: Loose Guidelines and Best Practices

- Develop a loose set of recommendations and best practices for designing time series libraries and frameworks.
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


## Topics

This is the PROTEINE !

Current, loosely defined topics: *subject to change and reorganization to avoid overlaps and repetitions*

- [Packaging, scope, wrappers, dependencies](https://github.com/injen-jb/LOTTS/wiki/Libraries-Content-and-Scope)
- Library design, Monoliths,...
- Naming conventions, Namespaces
- API design conventions
- Model semantics, methods
- Metadata, routing
- Parameter semantics and representation
- Hyper-parameters semantics and representation
- AutoML, Auto Models
- [Data representation](https://github.com/injen-jb/LOTTS/wiki/Data-representation)
- Operations, dockerization, industrialization, distributed ML Systems, black-box parametrization
- Logging
- Documentation commonalities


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

### Showcase Use Cases

Demonstrate the value of a unified approach with real-world examples or prototypes that integrate existing libraries based on the common guidelines.

## Contributors

<span style="color:red">=> **AT THIS STAGE CONTRIBUTORS ARE HYPOTHETICAL !**</span>

> 🔥 IF YOU FIND YOURSELF HERE AND WANT YOU REMOVED : Contact me @ think@injen.io and I'll remove you from the list immediately.


| Name      | Position      | Organization  | Link      |  Contacted |  Status |
|:----------|-------------|-------------|---------|:--------:|--------:|
| Adam Garson | Head of Marketing | TDengine | [link](https://https://www.linkedin.com/in/adamgarson/) | no | #na |
| Aleksander Molak | Author, Consultant - Causal AI for Everyone | University of Oxford - Lespire.io | [link](https://https://www.linkedin.com/in/aleksandermolak/) | yes | pending |
| Alexander März | Machine Learning Scientist | Adidas | [link](https://https://www.linkedin.com/in/alexander-m%C3%A4rz/) | no | #na |
| Alexandre Warembourg | Freelance Forecaster | Alexandre Warembourg | [link](https://https://www.linkedin.com/in/alexandre-warembourg/) | yes | participating |
| Andriy Burkov | Machine Learning Lead | TalentNeuron | [link](https://https://www.linkedin.com/in/andriyburkov/) | no | #na |
| Anna Simoni | Senior researcher | CNRS | [link](https://https://sites.google.com/view/simonianna/home) | no | #na |
| Armand Ruiz | Vice President of Product Management | IBM - AI Platform | [link](https://https://www.linkedin.com/in/armand-ruiz/) | no | #na |
| Benedikt Heidrich | Data Scientist | Mercedes Benz - SKTime | [link](https://https://www.linkedin.com/in/benedikt-heidrich/) | no | #na |
| Benjamin Dubreu | Freelance DataExpert | data-upskilling | [link](https://https://www.linkedin.com/in/benjamin-dubreu-data/) | no | #na |
| Bertrand Fabre | Data Engineer Freelance | Bertrand Fabre | [link](https://https://www.linkedin.com/in/bertrandfabre/) | no | #na |
| Bin Jiang | Senior Manager | Commonwealth Bank | [link](https://https://www.linkedin.com/in/bin-jiang-44918b28/) | no | #na |
| Bohdan Pavlyshenko | Senior Data Scientist | Base Operations | [link](https://https://www.linkedin.com/in/bpavlyshenko/) | no | #na |
| Boris Oreshkin | Principal Scientist | Amazon | [link](https://https://www.linkedin.com/in/boris-oreshkin-1710061a/) | no | #na |
| Brett Kennedy | Data Scientist - Book Author | Hogan88 | [link](https://https://www.linkedin.com/in/wbkenn/) | no | #na |
| Brice Fotzo | Tech Lead | HephIA | [link](https://https://www.linkedin.com/in/bricefotzo/) | yes | interested |
| Campbell Brown | CEO | PredictHQ | [link](https://https://www.linkedin.com/in/campbellbrown/) | no | #na |
| Caner Türkmen | Senior Applied Scientist | Amazon Web Services | [link](https://https://www.linkedin.com/in/acturkmen/) | no | #na |
| Carl McBride Ellis | Predictive analyst | SMLC Scientific Machine Learning Consulting | [link](https://https://www.linkedin.com/in/carl-mcbride-ellis/) | yes | interested |
| Christoph Bergmeir | Professor | Universidad de Granada | [link](https://https://www.linkedin.com/in/christoph-bergmeir-00711a14/) | no | #na |
| Damien Chambon | Founder | Atelier Data | [link](https://https://www.linkedin.com/in/damien-chambon/) | yes | pending |
| Daniel Sebag | Group Head of AI & Machine Learning | Sopra Steria Next | [link](https://https://www.linkedin.com/in/michel-sebag-677b1b7/) | yes | pending |
| Darko Matovski | CEO | CausaLens | [link](https://https://www.linkedin.com/in/matovski/) | no | #na |
| Deborah Bryant | US Policy Director | Open Source Initiative (OSI) | [link](https://https://www.linkedin.com/in/opengovernment/) | no | #na |
| Diego J. Pedregal | Full Professor of Predictive Analytics | Universidad de Castilla-La Mancha | [link](https://https://www.linkedin.com/in/djpedregal/) | no | #na |
| Eamonn Keogh | Professor | University of California, Riverside | [link](https://https://www.linkedin.com/in/eamonn-keogh-96ab25143/) | yes | pending |
| Eric Riddoch | Director of ML Platform | Eric Riddoch | [link](https://https://www.linkedin.com/in/eric-riddoch/) | no | #na |
| Erić Steve | Co-Founder | Open Source Initiative (OSI) | [link](https://https://www.linkedin.com/in/eri%C4%87-steve-a1678514b/) | no | #na |
| Felipe Angelim | Senior Data Scientist | Mercado Libre | [link](https://https://www.linkedin.com/in/felipe-angelim/) | no | #na |
| Florence Blazy | Open Source Hub Coordinator | Systematic Paris-Region | [link](https://https://www.linkedin.com/in/florence-blazy-9b796486/) | no | #na |
| Franck Carassus | Co-Founder | OpenDataSoft | [link](https://https://www.linkedin.com/in/franck-carassus/) | no | #na |
| François Goupil | COO | :probabl. - scikit-learn | [link](https://https://www.linkedin.com/in/fran%C3%A7ois-goupil/) | no | #na |
| Gabriela de Queiroz | Director of AI | Microsoft | [link](https://https://www.linkedin.com/in/gabrieladequeiroz/) | no | #na |
| Gaël Blondelle | Board Member | Open Source Initiative (OSI) | [link](https://https://www.linkedin.com/in/gblondelle/) | no | #na |
| Gael Penessot | Data Analytics & AI | Freelance | [link](https://https://www.linkedin.com/in/gael-penessot) | no | #na |
| Gael Varoquaux | Researcher - Founder | INRIA - :probabl. - scikit-learn | [link](https://https://www.linkedin.com/in/gael-varoquaux-a8391411/) | no | #na |
| Gary Deng | Senior Data Analytics Advisor | Prospera | [link](https://https://www.linkedin.com/in/gary-minfeng-deng/) | no | #na |
| Geoffrey Négiar | Founder - CEO | The Forecasting Company | [link](https://https://www.linkedin.com/in/geoffrey-negiar/) | no | #na |
| George Athanasopoulos | Associate Professor | Monash University - President, International Institute of Forecasters | [link](https://https://research.monash.edu/en/persons/george-athanasopoulos) | no | #na |
| Guillaume Lacronique | Digital Analytics Manager | BNP Paribas | [link](https://https://www.linkedin.com/in/guillaume-lacronique-475b22/) | no | #na |
| Guillaume Lemaitre | Open-source engineer | :probabl. | [link](https://https://www.linkedin.com/in/guillaume-lemaitre-b9404939/) | no | #na |
| Guillaume Saupin | CTO | Verteego | [link](https://https://www.linkedin.com/in/guillaume-saupin-5802aa31/) | no | #na |
| Hadi Kutabi | Research Assistant in AI and Optimization | Karlsruhe Institute of Technology | [link](https://https://www.linkedin.com/in/hadi-kutabi-a44102193/) | no | #na |
| Iana Iatsun | Artificial Intelligence Specialist | Banque de France | [link](https://https://www.linkedin.com/in/iaiatsun/) | no | #na |
| Ingrida Steponavičė | Research Fellow | Monach University | [link](https://https://users.monash.edu/~ingridas/) | no | #na |
| Ivan Svetunkov | Statistical Learning for Demand Forecasting | Lancaster University | [link](https://https://www.linkedin.com/in/isvetunkov/) | no | #na |
| Jack Rodenberg | Machine Learning and Data Science Consultant | Rheem Manufacturing | [link](https://https://www.linkedin.com/in/jrodenberg/) | yes | participating |
| Jakub Figura | Data Scientist Consultant | Lingaro | [link](https://https://www.linkedin.com/in/jakubfigura/) | yes | pending |
| Jan Gasthaus | Software Engineer | Meta | [link](https://https://www.linkedin.com/in/jan-gasthaus/) | no | #na |
| Jan Rathfelder | Senior Data Scientist | VOIDS | [link](https://https://www.linkedin.com/in/jan-rathfelder-14b36010) | no | #na |
| Jason Brownlee | Founder | Machine Learning Mastery - Super Fast Python | [link](https://https://www.linkedin.com/in/jasonbrownlee/) | no | #na |
| Jean-Baptiste Foncin | ML Engineer | BNP Cardif | [link](https://https://www.linkedin.com/in/jean-baptiste-f-77014b21/) | yes | participating |
| Jean-Luc Laurent | AI Specialist | Google | [link](https://https://www.linkedin.com/in/jeanluclaurent1/) | no | #na |
| Jean-Séverin Lair | Director Of Information Systems | Insee | [link](https://https://www.linkedin.com/in/jeanseverinlair/) | no | #na |
| Jeff Tao | CEO | TDengine | [link](https://https://www.linkedin.com/in/jhtao/) | no | #na |
| Jeffrey Tackes | Global Head of Forecasting, Principal Data Scientist | Kraft Heinz | [link](https://https://www.linkedin.com/in/jeffreytackes/) | no | #na |
| Juan Camilo Orduz | Principal Data Scientist | PyMC Labs | [link](https://https://www.linkedin.com/in/juanitorduz/) | no | #na |
| Julien Borrel | CEO | injen.io | [link](https://https://www.linkedin.com/in/injenio/) | yes | participating |
| Karim Khatib | Supply Chain Consultant | EyeOn | [link](https://https://www.linkedin.com/in/karim-khatib/) | no | #na |
| Karim Tadjeddine | Co-Founder and Senior Advisor | Partech Impact Fund | [link](https://https://www.linkedin.com/in/karimtadjeddine) | yes | pending |
| Kishan Manani | Machine learning and data science consultant | Gucci | [link](https://https://www.linkedin.com/in/kishanmanani/) | no | #na |
| Konrad Banachewicz | Principal Data Scientist | IKEA AI Lab | [link](https://https://www.linkedin.com/in/konrad-banachewicz/) | no | #na |
| Laurent Ferrara | Professor of International Economics | SKEMA Centre for Global Risks | [link](https://https://www.linkedin.com/in/laurent-ferrara-963b1812/) | no | #na |
| Léo Bourrel | CEO | IALab | [link](https://https://www.linkedin.com/in/leobourrel/) | yes | pending |
| Léon Jouet | Data Scientist | McKinsey & Company | [link](https://https://www.linkedin.com/in/l%C3%A9on-jouet-85387415b/) | no | #na |
| Leonidas Tsaprounis | Senior Data Scientist | Haleon | [link](https://https://www.linkedin.com/in/leonidas-tsaprounis-302ba882/) | no | #na |
| Lorenzo Stella | Senior Scientist at | Amazon Web Services | [link](https://https://www.linkedin.com/in/lorenzostella/) | no | #na |
| Lucas Bertola | Founder & CTO | Agicap | [link](https://https://www.linkedin.com/in/lucas-bertola/) | no | #na |
| Manu Joseph | Data Scientist | Walmart Global Tech India | [link](https://https://www.linkedin.com/in/manujosephv/) | yes | pending |
| Marco Cerliani | Data Scientist | A2A | [link](https://https://www.linkedin.com/in/marco-cerliani-b0bba714b/) | no | #na |
| Marco Gorelli | Senior Software Engineer | Quansight Labs | [link](https://https://www.linkedin.com/in/marcogorelli/) | no | #na |
| Mark Tenenholtz | VP of Data Science | Predelo | [link](https://https://www.linkedin.com/in/mark-tenenholtz-173a3a122/) | no | #na |
| Martin Mihelich | Professor, AI Researcher | Descartes & Mauss | [link](https://https://www.linkedin.com/in/martin-mihelich-3b422486/) | yes | interested |
| Matt Dancho | Founder | Business Science | [link](https://https://www.linkedin.com/in/mattdancho/) | no | #na |
| Matthieu Boussard | Head of R&D | Craft AI | [link](https://https://www.linkedin.com/in/matthieu-boussard-97817872/) | no | #na |
| Maurice NDiaye | Founder & CEO | Descartes & Mauss | [link](https://https://www.linkedin.com/in/maurice-ndiaye-543b2721/) | yes | interested |
| Maxime Esbelin | CEO & Founder | Datalyo | [link](https://https://www.linkedin.com/in/maximeesbelin/) | no | #na |
| Ményssa Cherifa-Luron | IA School | Coach - Teacher | [link](https://https://www.linkedin.com/in/menyssacherifaluron/) | yes | pending |
| Michael Freedman | CTO | TimescaleDB | [link](https://https://www.linkedin.com/in/mfreed/) | no | #na |
| Michele Trovero | Head of Forecasting R&D | SAS | [link](https://https://www.linkedin.com/in/michele-trovero-3b239a7/) | no | #na |
| Miguel Palencia-Olivar | ML Engineering & Data Engineering | Miguel Palencia-Olivar | [link](https://https://www.linkedin.com/in/mpalenciaolivar/) | no | #na |
| Mohamed Alani | Data Scientist | Freelance | [link](https://https://www.linkedin.com/in/mohamedalani1/) | no | #na |
| Morgan Gautherot | Data Scientist -Youtuber | Freelance - AIForYou | [link](https://https://www.linkedin.com/in/morgan-gautherot-phd-05a227108/) | no | #na |
| Nick Golding | Professor | Greta R | [link](https://https://www.thekids.org.au/contact-us/our-people/g/nick-golding/) | no | #na |
| Nick Tierney | Research software engineer | Greta R | [link](https://https://www.njtierney.com/about/) | no | #na |
| Nick Vidal | Head of Community | Open Source Initiative (OSI) | [link](https://https://www.linkedin.com/in/nickvidal/) | no | #na |
| Nicolas Vandeput | CEO & Founder | SupChains | [link](https://https://www.linkedin.com/in/vandeputnicolas/) | no | #na |
| Niels Bantilan | Chief ML Engineer | Union.ai - Pandas | [link](https://https://www.linkedin.com/in/nbantilan/) | no | #na |
| Olivier Grisel | Machine Learning Engineer | :probabl. | [link](https://https://www.linkedin.com/in/oliviergrisel/) | no | #na |
| Pascal Mignon | Data Scientist | QuantumBlack | [link](https://https://www.linkedin.com/in/pascalmignon/) | no | #na |
| Pau Labarta Bajo | Freelance | The Real-World ML guy | [link](https://https://www.linkedin.com/in/pau-labarta-bajo-4432074b/) | no | #na |
| Paul Dix | CTO | InfluxDB | [link](https://https://www.linkedin.com/in/pauldix/) | no | #na |
| Peter Cotton | Founder | Microprediction | [link](https://https://www.linkedin.com/in/petercotton/) | no | #na |
| Philip Stubbs | Partner | Atlantic Insight | [link](https://https://www.linkedin.com/in/philipandrewstubbs/) | yes | pending |
| Pierre Alexandre Pautrat | CTO | Bertvedere | [link](https://https://www.linkedin.com/in/pierrealexandrepautrat/details/experience/) | no | #na |
| Pierre Baudracco | President | Hub Open Source Systematic | [link](https://https://www.linkedin.com/in/pierre-baudracco-b845a02/) | yes | pending |
| Puwasala Gamakumara | Research Fellow | Monash University | [link](https://https://puwasala.netlify.app/) | no | #na |
| Quentin Gallea | Founder | The Causal Mindset | [link](https://https://www.linkedin.com/in/quentin-gallea-phd/) | yes | pending |
| Raphaël Hoogvliets | Tech Lead | Raphaël Hoogvliets | [link](https://https://www.linkedin.com/in/hoogvliets/) | no | #na |
| Ritchie Vink | CEO & Co-Founder | Polars | [link](https://https://www.linkedin.com/in/ritchievink/) | no | #na |
| Rob J Hyndman | Professor of Statistics | Monash University | [link](https://https://robjhyndman.com/about/) | no | #na |
| Robert Fildes | Distinguished Professor | Lancaster University | [link](https://https://www.linkedin.com/in/robert-fildes-9b70181/) | no | #na |
| Sankalp Gilda | Machine Learning Engineer | Stealth | [link](https://https://www.linkedin.com/in/sankalp-gilda/) | no | #na |
| Santiago Valdarrama | Founder | Tideily | [link](https://https://www.linkedin.com/in/svpino/) | no | #na |
| Santiago Viquez | Machine Learning Developer Advocate | NannyML | [link](https://https://www.linkedin.com/in/santiagoviquez/) | no | #na |
| Santona Tuli | Head of Data | Upsolver | [link](https://https://www.linkedin.com/in/santona-tuli/) | no | #na |
| Sean M. Law | Principal Data Scientist | Charles Schwab - Stumpy | [link](https://https://www.linkedin.com/in/seanmylaw/) | no | #na |
| Selma Souihel | P16 Project Head | INRIA - P16 Project | [link](https://https://www.linkedin.com/in/selma-souihel-phd-b33a151a5/) | no | #na |
| Sevvandi Kandanaarachchi | Senior Research Scientist Kandanaarachchi | CSIRO | [link](https://https://sevvandi.netlify.app/) | no | #na |
| Shu Fan | Senior Research Fellow | Monash University | [link](https://https://users.monash.edu.au/~shufan/) | no | #na |
| Simon Müller | CEO, Co-Founder | Data Zoo GmbH | [link](https://https://www.linkedin.com/in/simon-m%C3%BCller/) | no | #na |
| Simon Phipps | Standards & Policy Director | Open Source Initiative (OSI) | [link](https://https://www.linkedin.com/in/webmink/) | no | #na |
| Sławek Smyl | Distinguished Data Scientist | Walmart | [link](https://https://www.linkedin.com/in/s%C5%82awek-smyl-b40b325/) | no | #na |
| Soledad Galli | Data scientist | Train In Data - Feature-engine | [link](https://https://www.linkedin.com/in/soledad-galli/) | yes | pending |
| Solene Lancrenon | AI Engineer | Helsing | [link](https://https://www.linkedin.com/in/solene-lancrenon/) | no | pending |
| Sophie Viger | Managing Director | École 42 | [link](https://https://www.linkedin.com/in/sophie-viger-bbb5388/) | no | #na |
| Spyros Makridakis | Professor | University of Nicosia - INSEAD | [link](https://https://www.linkedin.com/in/spyros-makridakis-b2ba5a52/) | no | #na |
| Stefano Maffulli | Executive Director | Open Source Initiative (OSI) | [link](https://https://www.linkedin.com/in/maffulli/) | no | #na |
| Syed Afroz | Kaggle Grandmaster | Freelance | [link](https://https://www.linkedin.com/in/syed-afroz-70939914/) | no | #na |
| Sylvain Mousset | Chief Of Innovation | ANSSI | [link](https://https://www.linkedin.com/in/sylvain-mousset/) | no | #na |
| Thierry Carrez | Open source strategist, General Manager | OpenInfra Foundation | [link](https://https://www.linkedin.com/in/thierry-carrez-652662a/) | no | #na |
| Thierry Moudiki | Senior Data scientist | techtonique.net | [link](https://https://www.linkedin.com/in/thierry-moudiki/) | yes | interested |
| Thomas P | VP of Engineering | Agicap | [link](https://https://www.linkedin.com/in/thomas-p-0664769/) | no | #na |
| Tim Januschowski | Director of Engineering | Databricks | [link](https://https://www.linkedin.com/in/tim-januschowski/) | no | #na |
| Tyler Blume | Data Scientist Manager | Newell Brands | [link](https://https://www.linkedin.com/in/tyler-blume/) | no | #na |
| Valérian de Thézan de Gaussan | Data Architect | Valérian Engineering | [link](https://https://www.linkedin.com/in/valerian-de-thezan-de-gaussan/) | yes | participating |
| Van Ravoajanahary | Transvers Project Manager | Crédit Agricole CIB | [link](https://https://www.linkedin.com/in/van-ravoajanahary-557ab133/) | no | #na |
| Wojtek Kuberski | Co-Founder & CTO | NannyML | [link](https://https://www.linkedin.com/in/wojtek-kuberski/) | no | #na |
| Yann Allioux | AI - Project Lead | EDF R&D | [link](https://https://www.linkedin.com/in/yannallioux/) | no | #na |
| Yann Lechelle | CEO | :probabl. | [link](https://https://www.linkedin.com/in/ylechelle/) | yes | interested |
| Ying Fry | Business Manager | International Institute of Forecasters | [link](https://https://www.linkedin.com/in/ying-fry-a34738/) | no | #na |

> 🔥 IF YOU FIND YOURSELF HERE AND WANT YOU REMOVED : Contact me @ think@injen.io and I'll remove you from the list immediately.
