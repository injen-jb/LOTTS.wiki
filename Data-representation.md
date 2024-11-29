# Data representation

*This is probably the most important and **difficult** topic to address...*

Should cover all the flavors of data structures used in Time Series. In particular :

- univariate,
- multivariate,
- hierarchical,
- hierarchical univariate,
- hierarchical multivariate,
- panel, i.e many TS in the dataset,
- panel univariate,
- panel multivariate
- exogs/covariates, in univariate and multivariate contexts

## Goal

The goal is **NOT** to invent a new data format ala .parquet or Arrows.

It is to reason about structures within existing tools, i.e pandas/polars/numpy nd arrays.

Should starts with a deep analysis of the existing landscape of data representations in TS libs, some of which have their hown &laquo; data containers &raquo; :

- NixtlaVerse : *ok*
- Sktime : *pain*
- GluonTS : *pain*
- analyze others

*elaborate and reason **deep**, this problem is HARD.*


