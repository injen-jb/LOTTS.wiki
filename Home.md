# Toward a Common Representation of Time Series Operations

This project is an initiative to foster a collaborative dialogue between the editors of open-source Time Series libraries and a diverse [group of professionals](#contributors), including developers, data scientists, data engineers, academics, professors, researchers, consultants and forecasters.

The goal of this conversation is to collectively define a *Common Representation of Time Series Operations*, establishing a unified approach for how Time Series data and operations should (ideally) or could (realistically) be handled across the field.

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
- [statsmodels](https://www.statsmodels.org/) : Josef Perktold
- [Skforecast](https://skforecast.org/) : Joaquín Amat Rodrigo, Javier Escobar Ortiz
- [Functime](https://docs.functime.ai/) : Chris Lo
- [Linkedin Greykite](https://github.com/linkedin/greykite) : Albert Chen
- [Facebook Research Kats](https://facebookresearch.github.io/Kats/) : Xiaodong Jiang
- [Uber Orbit-ML](https://github.com/uber/orbit) : Edwin Ng, Zhishi Wang, Huigang Chen, Steve Yang, Slawek Smyl
- [Amazon GluonTS](https://ts.gluon.ai/stable/) : Boris Oreshkin
- [TSAI](https://github.com/timeseriesAI/tsai) : Ignacio Oguiza
- [Salesforce Merlion](https://github.com/salesforce/Merlion) : Aadyot Bhatnagar
- [Microsoft FLAML](https://github.com/microsoft/FLAML) : Chi Wang
- [Facebook prophet](https://facebook.github.io/prophet/) : Sean J. Taylor, Ben Letham, Cuong Duong
- [AutoGluon](https://auto.gluon.ai/)
- [PyOd](https://pyod.readthedocs.io/) : Dr. Yue Zhao
- other should be considered

Not directly Time Series libraries, but very often present in the practitioners tool belt:

- [.probabl: / scikit-learn](https://tsfresh.readthedocs.io/en/latest/) : Yann Lechelle, Gael Varoquaux, Guillaume Lemaitre
- [DMLC XGBoost](https://tsfresh.readthedocs.io/en/latest/) : Tianqi Chen, Hyunsu Cho
- [Microsoft LightGBM](https://tsfresh.readthedocs.io/en/latest/)
- [Stanford ML Group Ngboost](https://github.com/stanfordmlgroup/ngboost)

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

Theses fundamental tasks are often coordinated with pre and/or post operations:

- Exploratory data analysis,
- Feature engineering (generation, selection),
- Conformalization, hierarchical reconciliation,
- Model selection, ensembling,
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

Fragmentation of APIs, data, models, parameters, etc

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
| Adam Garson | Head of Marketing | <small>TDengine</small> | [https://www.linkedin.com/in/adamgarson/](https://https://www.linkedin.com/in/adamgarson/)  | no | pending |
| Aleksander Molak | Author, Consultant - Causal AI for Everyone | University of Oxford - Lespire.io | [https://www.linkedin.com/in/aleksandermolak/](https://https://www.linkedin.com/in/aleksandermolak/)  | no | pending |
| Alexander März | Machine Learning Scientist | Adidas | [https://www.linkedin.com/in/alexander-m%C3%A4rz/](https://https://www.linkedin.com/in/alexander-m%C3%A4rz/)  | no | pending |
| Alexandre Warembourg | Freelance Forecaster | Alexandre Warembourg | [https://www.linkedin.com/in/alexandre-warembourg/](https://https://www.linkedin.com/in/alexandre-warembourg/)  | yes | participating |
| andriy burkov | Machine Learning Lead | TalentNeuron | [https://www.linkedin.com/in/andriyburkov/](https://https://www.linkedin.com/in/andriyburkov/)  | no | pending |
| Anna SIMONI | Senior researcher | CNRS  | [https://sites.google.com/view/simonianna/home](https://https://sites.google.com/view/simonianna/home)  | no | pending |
| Benedikt Heidrich | Data Scientist | Mercedes Benz - SKTime | [https://www.linkedin.com/in/benedikt-heidrich/](https://https://www.linkedin.com/in/benedikt-heidrich/)  | no | pending |
| Benjamin Dubreu | Freelance DataExpert | data-upskilling | [https://www.linkedin.com/in/benjamin-dubreu-data/](https://https://www.linkedin.com/in/benjamin-dubreu-data/)  | no | pending |
| Bertrand Fabre | Data Engineer Freelance | Bertrand Fabre | [https://www.linkedin.com/in/bertrandfabre/](https://https://www.linkedin.com/in/bertrandfabre/)  | no | pending |
| Bin Jiang | Senior Manager | Commonwealth Bank | [https://www.linkedin.com/in/bin-jiang-44918b28/](https://https://www.linkedin.com/in/bin-jiang-44918b28/)  | no | pending |
| Bohdan Pavlyshenko | Senior Data Scientist | Base Operations | [https://www.linkedin.com/in/bpavlyshenko/](https://https://www.linkedin.com/in/bpavlyshenko/)  | no | pending |
| Boris Oreshkin | Principal Scientist | Amazon | [https://www.linkedin.com/in/boris-oreshkin-1710061a/](https://https://www.linkedin.com/in/boris-oreshkin-1710061a/)  | no | pending |
| Brett Kennedy | Data Scientist - Book Author | Hogan88 | [https://www.linkedin.com/in/wbkenn/](https://https://www.linkedin.com/in/wbkenn/)  | no | pending |
| Brice Fotzo | Tech Lead | HephIA | [https://www.linkedin.com/in/bricefotzo/](https://https://www.linkedin.com/in/bricefotzo/)  | no | pending |
| Campbell Brown | CEO | PredictHQ | [https://www.linkedin.com/in/campbellbrown/](https://https://www.linkedin.com/in/campbellbrown/)  | no | pending |
| Caner Türkmen | Senior Applied Scientist | Amazon Web Services | [https://www.linkedin.com/in/acturkmen/](https://https://www.linkedin.com/in/acturkmen/)  | no | pending |
| Carl McBride Ellis | Predictive analyst | SMLC Scientific Machine Learning Consulting | [https://www.linkedin.com/in/carl-mcbride-ellis/](https://https://www.linkedin.com/in/carl-mcbride-ellis/)  | no | pending |
| Christoph Bergmeir | Professor | Universidad de Granada | [https://www.linkedin.com/in/christoph-bergmeir-00711a14/](https://https://www.linkedin.com/in/christoph-bergmeir-00711a14/)  | no | pending |
| Darko Matovski | CEO | causaLens | [https://www.linkedin.com/in/matovski/](https://https://www.linkedin.com/in/matovski/)  | no | pending |
| Diego J. Pedregal | Full Professor of Predictive Analytics | Universidad de Castilla-La Mancha | [https://www.linkedin.com/in/djpedregal/](https://https://www.linkedin.com/in/djpedregal/)  | no | pending |
| Eamonn Keogh | Professor | University of California, Riverside | [https://www.linkedin.com/in/eamonn-keogh-96ab25143/](https://https://www.linkedin.com/in/eamonn-keogh-96ab25143/)  | no | pending |
| Eric Riddoch | Director of ML Platform |  | [https://www.linkedin.com/in/eric-riddoch/](https://https://www.linkedin.com/in/eric-riddoch/)  | no | pending |
| Felipe Angelim | Senior Data Scientist | Mercado Libre | [https://www.linkedin.com/in/felipe-angelim/](https://https://www.linkedin.com/in/felipe-angelim/)  | no | pending |
| Gabriela de Queiroz | Director of AI | Microsoft | [https://www.linkedin.com/in/gabrieladequeiroz/](https://https://www.linkedin.com/in/gabrieladequeiroz/)  | no | pending |
| Gael Penessot | Data Analytics & AI | Freelance | [https://www.linkedin.com/in/gael-penessot](https://https://www.linkedin.com/in/gael-penessot)  | no | pending |
| Gael Varoquaux | Researcher - Founder | INRIA - :probabl. - scikit-learn | [https://www.linkedin.com/in/gael-varoquaux-a8391411/](https://https://www.linkedin.com/in/gael-varoquaux-a8391411/)  | no | pending |
| Gary Deng | Senior Data Analytics Advisor | Prospera | [https://www.linkedin.com/in/gary-minfeng-deng/](https://https://www.linkedin.com/in/gary-minfeng-deng/)  | no | pending |
| Geoffrey Négiar | Founder - CEO | The Forecasting Company | [https://www.linkedin.com/in/geoffrey-negiar/](https://https://www.linkedin.com/in/geoffrey-negiar/)  | no | pending |
| George Athanasopoulos | Associate Professor | Monash University - President, International Institute of Forecasters | [https://research.monash.edu/en/persons/george-athanasopoulos](https://https://research.monash.edu/en/persons/george-athanasopoulos)  | no | pending |
| Guillaume Lemaitre | Open-source engineer |  :probabl. | [https://www.linkedin.com/in/guillaume-lemaitre-b9404939/](https://https://www.linkedin.com/in/guillaume-lemaitre-b9404939/)  | no | pending |
| Guillaume Saupin | CTO | Verteego | [https://www.linkedin.com/in/guillaume-saupin-5802aa31/](https://https://www.linkedin.com/in/guillaume-saupin-5802aa31/)  | no | pending |
| Hadi Kutabi | Research Assistant in AI and Optimization | Karlsruhe Institute of Technology | [https://www.linkedin.com/in/hadi-kutabi-a44102193/](https://https://www.linkedin.com/in/hadi-kutabi-a44102193/)  | no | pending |
| Ingrida Steponavičė | Research Fellow | Monach University | [https://users.monash.edu/~ingridas/](https://https://users.monash.edu/~ingridas/)  | no | pending |
| Ivan Svetunkov | Statistical Learning for Demand Forecasting | Lancaster University | [https://www.linkedin.com/in/isvetunkov/](https://https://www.linkedin.com/in/isvetunkov/)  | no | pending |
| Jack Rodenberg | Machine Learning and Data Science Consultant | Rheem Manufacturing | [https://www.linkedin.com/in/jrodenberg/](https://https://www.linkedin.com/in/jrodenberg/)  | no | pending |
| Jakub Figura | Data Scientist Consultant | Lingaro | [https://www.linkedin.com/in/jakubfigura/](https://https://www.linkedin.com/in/jakubfigura/)  | no | pending |
| Jan Gasthaus | Software Engineer | Meta | [https://www.linkedin.com/in/jan-gasthaus/](https://https://www.linkedin.com/in/jan-gasthaus/)  | no | pending |
| Jan Rathfelder | Senior Data Scientist | VOIDS | [https://www.linkedin.com/in/jan-rathfelder-14b36010](https://https://www.linkedin.com/in/jan-rathfelder-14b36010)  | no | pending |
| Jason Brownlee | Founder |  Super Fast Python - Machine Learning Mastery | [https://www.linkedin.com/in/jasonbrownlee/](https://https://www.linkedin.com/in/jasonbrownlee/)  | no | pending |
| Jean-Baptiste Foncin | ML Engineer | BNP Cardif | [https://www.linkedin.com/in/jean-baptiste-f-77014b21/](https://https://www.linkedin.com/in/jean-baptiste-f-77014b21/)  | no | pending |
| Jeff Tao | CEO | TDengine | [https://www.linkedin.com/in/jhtao/](https://https://www.linkedin.com/in/jhtao/)  | no | pending |
| Jeffrey Tackes | Global Head of Forecasting, Principal Data Scientist | Kraft Heinz | [https://www.linkedin.com/in/jeffreytackes/](https://https://www.linkedin.com/in/jeffreytackes/)  | no | pending |
| Juan Camilo Orduz | Principal Data Scientist | PyMC Labs | [https://www.linkedin.com/in/juanitorduz/](https://https://www.linkedin.com/in/juanitorduz/)  | no | pending |
| Julien Borrel | CEO | injen.io | [https://www.linkedin.com/in/injenio/](https://https://www.linkedin.com/in/injenio/)  | yes | participating |
| Karim Khatib | Supply Chain Consultant | EyeOn | [https://www.linkedin.com/in/karim-khatib/](https://https://www.linkedin.com/in/karim-khatib/)  | no | pending |
| Karim Tadjeddine | Co-Founder and Senior Advisor | Partech Impact Fund | [https://www.linkedin.com/in/karimtadjeddine](https://https://www.linkedin.com/in/karimtadjeddine)  | no | pending |
| Kishan Manani | Machine learning and data science consultant | Gucci | [https://www.linkedin.com/in/kishanmanani/](https://https://www.linkedin.com/in/kishanmanani/)  | no | pending |
| Konrad Banachewicz | Principal Data Scientist | IKEA AI Lab | [https://www.linkedin.com/in/konrad-banachewicz/](https://https://www.linkedin.com/in/konrad-banachewicz/)  | no | pending |
| Laurent Ferrara | Professor of International Economics | SKEMA Centre for Global Risks | [https://www.linkedin.com/in/laurent-ferrara-963b1812/](https://https://www.linkedin.com/in/laurent-ferrara-963b1812/)  | no | pending |
| Léon Jouet | Data Scientist | McKinsey & Company | [https://www.linkedin.com/in/l%C3%A9on-jouet-85387415b/](https://https://www.linkedin.com/in/l%C3%A9on-jouet-85387415b/)  | no | pending |
| Leonidas Tsaprounis | Senior Data Scientist | Haleon | [https://www.linkedin.com/in/leonidas-tsaprounis-302ba882/](https://https://www.linkedin.com/in/leonidas-tsaprounis-302ba882/)  | no | pending |
| Lorenzo Stella | Senior Scientist at  | Amazon Web Services | [https://www.linkedin.com/in/lorenzostella/](https://https://www.linkedin.com/in/lorenzostella/)  | no | pending |
| Lucas Bertola | Founder & CTO | Agicap | [https://www.linkedin.com/in/lucas-bertola/](https://https://www.linkedin.com/in/lucas-bertola/)  | no | pending |
| Manu Joseph | Data Scientist  | Walmart Global Tech India | [https://www.linkedin.com/in/manujosephv/](https://https://www.linkedin.com/in/manujosephv/)  | no | pending |
| Marco Cerliani | Data Scientist | A2A | [https://www.linkedin.com/in/marco-cerliani-b0bba714b/](https://https://www.linkedin.com/in/marco-cerliani-b0bba714b/)  | no | pending |
| Marco Gorelli | Senior Software Engineer | Quansight Labs | [https://www.linkedin.com/in/marcogorelli/](https://https://www.linkedin.com/in/marcogorelli/)  | no | pending |
| Marco Peixeiro | Senior AI Scientist | Nixtla | [https://www.linkedin.com/in/marco-peixeiro/](https://https://www.linkedin.com/in/marco-peixeiro/)  | no | pending |
| Mark Tenenholtz | VP of Data Science | Predelo | [https://www.linkedin.com/in/mark-tenenholtz-173a3a122/](https://https://www.linkedin.com/in/mark-tenenholtz-173a3a122/)  | no | pending |
| Matt Dancho | Founder | Business Science | [https://www.linkedin.com/in/mattdancho/](https://https://www.linkedin.com/in/mattdancho/)  | no | pending |
| Maurice NDiaye | Founder & CEO | Descartes & Mauss | [https://www.linkedin.com/in/maurice-ndiaye-543b2721/](https://https://www.linkedin.com/in/maurice-ndiaye-543b2721/)  | no | pending |
| Ményssa Cherifa-Luron | IA School | Coach - Teacher | [https://www.linkedin.com/in/menyssacherifaluron/](https://https://www.linkedin.com/in/menyssacherifaluron/)  | no | pending |
| Michael Freedman | CTO | TimescaleDB | [https://www.linkedin.com/in/mfreed/](https://https://www.linkedin.com/in/mfreed/)  | no | pending |
| Miguel Palencia-Olivar | ML Engineering & Data Engineering | Miguel Palencia-Olivar | [https://www.linkedin.com/in/mpalenciaolivar/](https://https://www.linkedin.com/in/mpalenciaolivar/)  | no | pending |
| Morgan Gautherot | Data Scientist -Youtuber | Freelance - AIForYou | [https://www.linkedin.com/in/morgan-gautherot-phd-05a227108/](https://https://www.linkedin.com/in/morgan-gautherot-phd-05a227108/)  | no | pending |
| Nick Golding | Professor | Greta R | [https://www.thekids.org.au/contact-us/our-people/g/nick-golding/](https://https://www.thekids.org.au/contact-us/our-people/g/nick-golding/)  | no | pending |
| Nick Tierney | Research software engineer | Greta R | [https://www.njtierney.com/about/](https://https://www.njtierney.com/about/)  | no | pending |
| Nicolas Vandeput | CEO & Founder | SupChains | [https://www.linkedin.com/in/vandeputnicolas/](https://https://www.linkedin.com/in/vandeputnicolas/)  | no | pending |
| Niels Bantilan | Chief ML Engineer | Union.ai - Pandas | [https://www.linkedin.com/in/nbantilan/](https://https://www.linkedin.com/in/nbantilan/)  | no | pending |
| Olivier Grisel | Machine Learning Engineer | :probabl. | [https://www.linkedin.com/in/oliviergrisel/](https://https://www.linkedin.com/in/oliviergrisel/)  | no | pending |
| Pascal Mignon | Data Scientist | QuantumBlack | [https://www.linkedin.com/in/pascalmignon/](https://https://www.linkedin.com/in/pascalmignon/)  | no | pending |
| Pau Labarta Bajo | Freelance | The Real-World ML guy | [https://www.linkedin.com/in/pau-labarta-bajo-4432074b/](https://https://www.linkedin.com/in/pau-labarta-bajo-4432074b/)  | no | pending |
| Paul Dix | CTO | InfluxDB | [https://www.linkedin.com/in/pauldix/](https://https://www.linkedin.com/in/pauldix/)  | no | pending |
| Peter Cotton | Founder | Microprediction | [https://www.linkedin.com/in/petercotton/](https://https://www.linkedin.com/in/petercotton/)  | no | pending |
| Philip Stubbs | Partner | Atlantic Insight | [https://www.linkedin.com/in/philipandrewstubbs/](https://https://www.linkedin.com/in/philipandrewstubbs/)  | no | pending |
| Puwasala Gamakumara | Research Fellow | Monash University | [https://puwasala.netlify.app/](https://https://puwasala.netlify.app/)  | no | pending |
| Quentin Gallea | Founder | The Causal Mindset | [https://www.linkedin.com/in/quentin-gallea-phd/](https://https://www.linkedin.com/in/quentin-gallea-phd/)  | no | pending |
| Ritchie Vink | CEO & Co-Founder | Polars | [https://www.linkedin.com/in/ritchievink/](https://https://www.linkedin.com/in/ritchievink/)  | no | pending |
| RobJHyndman | Professor of Statistics | Monash University | [https://robjhyndman.com/about/](https://https://robjhyndman.com/about/)  | no | pending |
| Robert Fildes | Distinguished Professor | Lancaster University | [https://www.linkedin.com/in/robert-fildes-9b70181/](https://https://www.linkedin.com/in/robert-fildes-9b70181/)  | no | pending |
| Sankalp Gilda | Machine Learning Engineer | Stealth | [https://www.linkedin.com/in/sankalp-gilda/](https://https://www.linkedin.com/in/sankalp-gilda/)  | no | pending |
| Santiago Valdarrama | Founder | Tideily | [https://www.linkedin.com/in/svpino/](https://https://www.linkedin.com/in/svpino/)  | no | pending |
| Santiago Viquez | Machine Learning Developer Advocate | NannyML | [https://www.linkedin.com/in/santiagoviquez/](https://https://www.linkedin.com/in/santiagoviquez/)  | no | pending |
| Sean M. Law | Principal Data Scientist | Charles Schwab - Stumpy | [https://www.linkedin.com/in/seanmylaw/](https://https://www.linkedin.com/in/seanmylaw/)  | no | pending |
| Selma Souihel | P16 Project Head | INRIA - P16 Project | [https://www.linkedin.com/in/selma-souihel-phd-b33a151a5/](https://https://www.linkedin.com/in/selma-souihel-phd-b33a151a5/)  | no | pending |
| Sevvandi Kandanaarachchi | Senior Research Scientist Kandanaarachchi | CSIRO | [https://sevvandi.netlify.app/](https://https://sevvandi.netlify.app/)  | no | pending |
| Shu Fan | Senior Research Fellow | Monash University | [https://users.monash.edu.au/~shufan/](https://https://users.monash.edu.au/~shufan/)  | no | pending |
| Simon Müller | CEO, Co-Founder | Data Zoo GmbH | [https://www.linkedin.com/in/simon-m%C3%BCller/](https://https://www.linkedin.com/in/simon-m%C3%BCller/)  | no | pending |
| Sławek Smyl | Distinguished Data Scientist | Walmart | [https://www.linkedin.com/in/s%C5%82awek-smyl-b40b325/](https://https://www.linkedin.com/in/s%C5%82awek-smyl-b40b325/)  | no | pending |
| Soledad Galli | Data scientist | Train In Data - Feature-engine | [https://www.linkedin.com/in/syed-afroz-70939914/](https://https://www.linkedin.com/in/syed-afroz-70939914/)  | no | pending |
| Spyros Makridakis | Professor | University of Nicosia - INSEAD | [https://www.linkedin.com/in/spyros-makridakis-b2ba5a52/](https://https://www.linkedin.com/in/spyros-makridakis-b2ba5a52/)  | no | pending |
| Syed Afroz | Kaggle Grandmaster | Freelance | [https://www.linkedin.com/in/syed-afroz-70939914/](https://https://www.linkedin.com/in/syed-afroz-70939914/)  | no | pending |
| Thierry Moudiki | Senior Data scientist | techtonique.net | [https://www.linkedin.com/in/thierry-moudiki/](https://https://www.linkedin.com/in/thierry-moudiki/)  | no | pending |
| Thomas P | VP of Engineering | Agicap | [https://www.linkedin.com/in/thomas-p-0664769/](https://https://www.linkedin.com/in/thomas-p-0664769/)  | no | pending |
| Tim Januschowski | Director of Engineering | Databricks | [https://www.linkedin.com/in/tim-januschowski/](https://https://www.linkedin.com/in/tim-januschowski/)  | no | pending |
| Tyler Blume | Data Scientist Manager | Newell Brands | [https://www.linkedin.com/in/tyler-blume/](https://https://www.linkedin.com/in/tyler-blume/)  | no | pending |
| Wojtek Kuberski | Co-Founder & CTO | NannyML | [https://www.linkedin.com/in/wojtek-kuberski/](https://https://www.linkedin.com/in/wojtek-kuberski/)  | no | pending |
| Yann Allioux | AI - Project Lead | EDF R&D | [https://www.linkedin.com/in/yannallioux/](https://https://www.linkedin.com/in/yannallioux/)  | no | pending |
| Yann Lechelle | CEO | :probabl. | [https://www.linkedin.com/in/ylechelle/](https://https://www.linkedin.com/in/ylechelle/)  | no | pending |
| Ying Fry | Business Manager | International Institute of Forecasters | [https://www.linkedin.com/in/ying-fry-a34738/](https://https://www.linkedin.com/in/ying-fry-a34738/)  | no | pending |


> 🔥 IF YOU FIND YOURSELF HERE AND WANT YOU REMOVED : Contact me @ think@injen.io and I'll remove you from the list immediately.
