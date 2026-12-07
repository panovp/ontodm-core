# OntoDM-core — Ontology of Core Data Mining Entities

[![Paper](https://img.shields.io/badge/Data%20Min%20Knowl%20Disc-10.1007%2Fs10618--014--0363--0-blue)](https://doi.org/10.1007/s10618-014-0363-0)
[![BioPortal](https://img.shields.io/badge/BioPortal-ONTODM--CORE-green)](https://bioportal.bioontology.org/ontologies/ONTODM-CORE)
[![OWL](https://img.shields.io/badge/OWL%202-DL-orange)](https://www.w3.org/TR/owl2-overview/)
[![PURL](https://img.shields.io/badge/PURL-purl.org%2Fontodm-lightgrey)](https://purl.org/ontodm)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)

**OntoDM-core** is an ontology of the core entities of **data mining** — datasets, data mining
tasks, generalizations (models, patterns, clusterings), data mining algorithms, their
implementations and executions, constraints and data mining scenarios. It provides a formal,
reasoner-ready vocabulary for describing data mining research and practice, with special attention
to **mining structured data**: multi-target, multi-label, hierarchical, time-series and other
structured-output problems.

OntoDM-core is built on the **BFO / OBI / IAO / RO** stack, follows **OBO Foundry** principles, and
uses the generic ontology of datatypes [OntoDT](https://github.com/panovp/ontodt) to characterise
data. Its taxonomies of datasets, tasks, generalizations and algorithms are all derived from the
**datatype** of the data they operate on.

---

## Table of contents

- [Why OntoDM-core?](#why-ontodm-core)
- [Repository contents](#repository-contents)
- [Quick start](#quick-start)
- [Ontology at a glance](#ontology-at-a-glance)
- [Design: three layers](#design-three-layers)
- [Upper-level alignment and imports](#upper-level-alignment-and-imports)
- [Core entities](#core-entities)
- [Taxonomies](#taxonomies)
- [Use cases](#use-cases)
- [Querying OntoDM-core](#querying-ontodm-core)
- [Evaluation](#evaluation)
- [Known limitations](#known-limitations)
- [Related resources](#related-resources)
- [How to cite](#how-to-cite)
- [Authors](#authors)
- [License](#license)

---

## Why OntoDM-core?

Data mining has many overlapping vocabularies and few shared, formal definitions. The same word —
*model*, *algorithm*, *task* — can refer to a specification, a piece of software, or a run of that
software. This makes it hard to annotate experiments, compare results across studies, or query
repositories of datasets and models.

OntoDM-core addresses this by:

- **Separating specification, implementation and application** — e.g. a *data mining algorithm*
  (a plan specification), its *implementation* (runnable software with parameters) and its
  *execution* (a process that takes a dataset and produces a generalization).
- **Grounding everything in datatypes** — via [OntoDT](https://github.com/panovp/ontodt), so a task
  such as *multi-label classification* is formally defined by the datatype of its output (a *set of
  discrete* values), and a reasoner can link datasets, tasks and algorithms automatically.
- **Covering structured data mining** — tasks, generalizations and algorithms for multi-target
  prediction, multi-label classification, hierarchical classification (tree- and DAG-based),
  time-series prediction, and data streams.
- **Supporting complex settings** — constraints and constraint-based data mining tasks, inductive
  queries and data mining scenarios / workflows.
- **Reusing community standards** — BFO, OBI, IAO and RO, so annotations interoperate with
  biomedical and other domain ontologies.

---

## Repository contents

| Path | Description |
|------|-------------|
| [`OntoDM.owl`](OntoDM.owl) | **OntoDM-core**, current version **2.0** (OWL 2, OWL/XML syntax). Ontology IRI: `http://www.ontodm.com/OntoDM-core/`. |
| [`external.owl`](external.owl) | External upper/mid-level terms: imports the full **IAO** (which brings **BFO** and **RO**) and `external_OBI.owl`. Resolves via `https://purl.org/ontodm/external`. |
| [`external_OBI.owl`](external_OBI.owl) | **OBI** classes and properties extracted with the OntoFox service (MIREOT). Resolves via `https://purl.org/ontodm/externalOBI`. |
| [`version_1/`](version_1) | **Version 1** — the release described in the 2014 DMKD paper. |
| `version_1/OntoDM.owl` | OntoDM-core v1. |
| `version_1/OntoDT.owl` | The OntoDT version used by v1. |
| `version_1/clus_instances.owl` | Instances for the **CLUS / predictive clustering trees** use case. |
| `version_1/OntoDMUseCase1.owl` | Small validation/use-case ontology. |
| `version_1/external*.owl` | External terms used by v1. |
| [`LICENSE`](LICENSE) | Creative Commons Attribution 4.0 International (CC BY 4.0). |

### Import structure

```
OntoDM.owl  (https://purl.org/ontodm)
├── https://purl.org/ontodt           → OntoDT: generic datatypes (ISO/IEC 11404)
├── https://purl.org/ontodt/dmtypes   → data mining specific datatypes
└── https://purl.org/ontodm/external  → external.owl
    ├── http://purl.obolibrary.org/obo/iao.owl  (IAO + BFO + RO)
    └── https://purl.org/ontodm/externalOBI     → external_OBI.owl (OBI terms via OntoFox)
```

The **development version** is always resolvable at **<https://purl.org/ontodm>**.

---

## Quick start

**Open in Protégé**

1. Download [Protégé](https://protege.stanford.edu/) (5.x).
2. *File → Open from URL…* → `https://purl.org/ontodm`
   (imports resolve via their PURLs; an internet connection is needed the first time).
3. Run a reasoner (*Reasoner → HermiT*) to see the inferred hierarchy.

**Browse online**

- BioPortal: <https://bioportal.bioontology.org/ontologies/ONTODM-CORE>

**Work offline / in pipelines (ROBOT)**

Map the import PURLs to local files with an XML catalog, then merge, reason or convert:

```xml
<!-- catalog-v001.xml -->
<catalog prefer="public" xmlns="urn:oasis:names:tc:entity:xmlns:xml:catalog">
  <uri name="https://purl.org/ontodt"             uri="../ontodt/OntoDT.owl"/>
  <uri name="https://purl.org/ontodt/dmtypes"     uri="../ontodt/OntoDT_DMtypes.owl"/>
  <uri name="https://purl.org/ontodm/external"    uri="external.owl"/>
  <uri name="https://purl.org/ontodm/externalOBI" uri="external_OBI.owl"/>
</catalog>
```

```bash
robot --catalog catalog-v001.xml merge -i OntoDM.owl -o ontodm-merged.ttl
robot --catalog catalog-v001.xml reason --reasoner HermiT -i OntoDM.owl -o ontodm-inferred.owl
```

`OntoDM.owl` is in **OWL/XML** syntax; convert it (e.g. with ROBOT, as above) before loading it in
RDF-only tools such as rdflib.

---

## Ontology at a glance

| | `OntoDM.owl` (v2.0, without imports) |
|---|---:|
| Classes | 661 |
| Object properties | 29 (mostly reused from OBI, RO, IAO) |
| Data properties | 8 |
| Named individuals | 9 |
| `SubClassOf` axioms | 1,124 |
| `DisjointClasses` axioms | 247 |
| Logical consistency | consistent, 0 unsatisfiable classes (HermiT, with OntoDT and DMtypes) |

*Counts computed from the OWL file in this repository. The 2014 paper reports metrics for v1
together with its use-case instances (see [Evaluation](#evaluation)).*

---

## Design: three layers

OntoDM-core is organised in **three layers**, orthogonal to the usual upper / mid / domain levels:

| Layer | Nature (BFO/OBI/IAO) | Examples |
|---|---|---|
| **Specification** | information content entities — *what is specified* | data mining algorithm (IAO *plan specification*), data mining task (IAO *objective specification*), generalization specification, dataset specification, constraint specification |
| **Implementation** | realizable entities / concretizations — *what can be run or applied* | data mining algorithm implementation (with parameters), generalization (a model that can be applied), data mining operator (a role) |
| **Application** | planned processes — *what happens* | data mining algorithm execution, generalization execution, evaluation, sampling, workflow execution |

Entities are linked **across layers**: a specification *is concretized as* an implementation, which
*is realized by* an application (process). Within a layer, `is-a` and `part-of` are used.

```
data mining algorithm ──is_concretized_as──▶ data mining algorithm implementation
        (specification)                               (implementation)
                                                            │ realized by
                                                            ▼
            DM-dataset ──has_specified_input──▶ data mining algorithm execution ──has_specified_output──▶ generalization
                                                  (application)       │
                                                                       └──achieves_planned_objective──▶ data mining task
```

---

## Upper-level alignment and imports

- **BFO** — upper-level ontology (continuants, occurrents, roles, qualities).
- **RO** — standard relations (`has_part`, `part_of`, `has_participant`, `precedes`, …).
- **IAO** — information entities: *plan specification*, *objective specification*, *data item*,
  *data set*, *document*, …
- **OBI** — *planned process*, *data representational model*, *protocol*, and the core OBI relations
  (`has_specified_input`, `has_specified_output`, `is_concretization_of`, `realizes`,
  `achieves_planned_objective`, …).
- **OntoDT** and **OntoDT-DMtypes** — datatypes and data-mining-specific dataset types.

External terms are imported following the **MIREOT** principle (OBI terms extracted with
**OntoFox**).

---

## Core entities

| Entity | Definition in OntoDM-core (simplified) | Key axioms |
|---|---|---|
| **DM-dataset** | an IAO *data set* whose parts are data examples | `has_part some data example`, `has_quality some dataset quality`, `has_representation some dataset representation` |
| **Data specification** | describes the datatype of the data: *descriptive* (input) and *output* (target) parts, built from OntoDT datatypes | dataset / data stream specifications: labeled (completely, semi-, partially) and unlabeled |
| **Data mining task** | an IAO *objective specification* — the objective an algorithm must achieve on a dataset to produce a generalization | `has_part some datatype` |
| **Generalization** | the outcome of a data mining task — predictive model, pattern set, clustering, probability distribution, or an ensemble of these | `is_concretization_of some generalization specification`, `is_specified_output_of some data mining algorithm execution` |
| **Generalization specification** | the specification of a generalization in terms of its data and language | e.g. predictive model specification `has_part some descriptive data specification`, `has_part some output data specification` |
| **Data mining algorithm** | an IAO *plan specification* that solves a data mining task | `has_part some data mining task`, `has_part some generalization specification`, `has_part some document` |
| **Data mining algorithm implementation** | runnable software (with parameters) concretizing an algorithm | `is_concretization_of some data mining algorithm` |
| **Data mining algorithm execution** | an OBI *planned process* that runs an implementation | `has_specified_input some DM-dataset`, `has_specified_output some generalization`, `realizes some data mining operator`, `achieves_planned_objective some data mining task` |
| **Constraint** | a *data representational model*: primitive (language or evaluation; hard, soft or optimization) or complex (primitives combined with a combining function) | — |
| **Constraint-based data mining task** | a data mining task together with constraint specifications | `has_part some data mining task`, `has_part some constraint specification` |
| **Data mining scenario / workflow** | a scenario extends the OBI *protocol*; a workflow concretizes it; a workflow execution applies it | includes query specifications such as *inductive query* |

---

## Taxonomies

All taxonomies are rooted in the **datatype** of the data, as defined in OntoDT / OntoDT-DMtypes.

### Data mining tasks

The first level follows Džeroski's general framework for data mining:
**predictive modelling**, **pattern discovery**, **clustering** and **probability distribution
estimation** — each in a **batch** and an **online** (data stream) variant. Predictive modelling is
further split by labelling (supervised / semi-supervised) and by output type:

```
data mining task
├── batch data mining task
│   ├── batch clustering task
│   ├── batch pattern discovery task
│   ├── batch probability distribution estimation task
│   └── batch predictive modeling task
│       ├── supervised predictive modelling task
│       │   ├── supervised primitive output prediction task
│       │   │   └── feature-based: flat classification (binary, multi-class), regression
│       │   └── supervised structured output prediction task
│       │       └── feature-based:
│       │           ├── multi-target prediction (classification: binary / multi-class; regression)
│       │           ├── multi-label classification
│       │           ├── hierarchical classification (tree- / DAG-based; single / multiple
│       │           │   label paths; full / partial depth labelling)
│       │           └── time-series prediction
│       └── semi-supervised predictive modelling task  (primitive / structured output)
└── online data mining task  (same structure, for data streams)
```

Each task is defined by the datasets it applies to, e.g.

```
Class: supervised multi-label classification task
    SubClassOf: has_part some
        (feature-based completely labeled data without missing values and with set of discrete output
         or feature-based completely labeled data with missing values and with set of discrete output)
```

### Datasets

Dataset (and data stream) specifications are classified by labelling and datatype:
**unlabeled** (feature-based, structure-based, transactional) and **labeled** —
*completely*, *semi-* and *partially* labeled — with **primitive** or **structured** output, with or
without missing values. The detailed dataset datatypes come from
OntoDT-DMtypes (`OntoDT_DMtypes.owl` in the [OntoDT repository](https://github.com/panovp/ontodt)).

### Generalizations

```
generalization
├── single generalization: predictive model, pattern (set), clustering, probability distribution
└── ensemble of generalizations: predictive models ensemble, pattern set ensemble,
                                 clustering ensemble, probability distribution ensemble
```

Generalizations are further characterised by their **language** — decision trees, decision rules,
Bayesian nets, neural nets, graphical models, Markov chains.

### Data mining algorithms

Algorithms are classified by the **task** they solve and the **generalization** they produce:

```
data mining algorithm
├── single generalization algorithm
│   ├── clustering / pattern discovery / probability distribution estimation algorithm
│   └── predictive modeling algorithm
│       ├── for primitive output: flat classification (binary, multi-class), regression
│       └── for structured output: multi-target (classification, regression), multi-label,
│           hierarchical classification (global / local classifier approaches: GC, LCN, LCPN, LCL;
│           tree- and DAG-based), time-series prediction
└── ensemble algorithm
    └── predictive modelling ensembles: Bagging, Boosting, Random Forest, Random Subspaces,
        Stacking, SubBag, …
```

Alongside these, the ontology covers **evaluation algorithms** (cross-validation, separate test set,
train-test split, train set) and their executions, **dataset sampling** processes (bootstrap,
cross-validation, holdout), and **generalization execution and evaluation**.

---

## Use cases

As described in the 2014 paper:

1. **Annotating algorithms, datasets and results — CLUS / predictive clustering trees.** The
   specification layer was populated with the tasks, generalization specifications, algorithms and
   datasets used in CLUS studies (29 tasks, 22 generalization specifications, 48 algorithms,
   79 datasets; see `version_1/clus_instances.owl`). After reasoning, SPARQL queries answer
   questions such as *which algorithms produce predictive clustering trees?*
2. **QSAR and drug discovery.** OntoDM-core combined with the DDI ontology to annotate QSAR studies
   in the context of the Robot Scientist *Eve*, applied to the Guha Artemisinin dataset.
3. **Mid-level ontology for other resources** — e.g. Exposé, the ontology for machine-learning
   experiments.
4. **Text mining.** OntoDM-core terms (e.g. *cross-validation*, *regression model*) used to support
   named-entity recognition in scientific text (ART corpus).

---

## Querying OntoDM-core

*Which algorithms address which data mining task?* (SPARQL 1.1, run on the merged ontology produced
by `robot merge`, see [Quick start](#quick-start)):

```sparql
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX owl:  <http://www.w3.org/2002/07/owl#>
PREFIX ro:   <http://www.obofoundry.org/ro/ro.owl#>
PREFIX dm:   <http://www.ontodm.com/OntoDM-core/>

SELECT ?algorithm ?task
WHERE {
  ?alg rdfs:subClassOf+ dm:OntoDM_000038 ;            # data mining algorithm
       rdfs:label ?algorithm ;
       rdfs:subClassOf [ owl:onProperty ro:has_part ; owl:someValuesFrom ?t ] .
  ?t   rdfs:subClassOf* dm:OntoDM_000098 ;             # data mining task
       rdfs:label ?task .
}
ORDER BY ?task ?algorithm
```

Sample output:

| algorithm | task |
|---|---|
| binary classification algorithm | supervised binary classification task |
| multi-class classification algorithm | supervised multi-class classification task |
| multi-label classification algorithm | supervised multi-label classification task |
| hierarchical classification algorithm | supervised hierarchical classification task |
| LCPN DAG based HC algorithm for single path prediction | DAG based hierarchical classification task with single label paths |
| … | … |

Useful IRIs:

| Class | IRI |
|---|---|
| data mining algorithm | `dm:OntoDM_000038` |
| data mining task | `dm:OntoDM_000098` |
| data mining algorithm execution | `dm:OntoDM_000033` |
| data mining algorithm implementation | `dm:OntoDM_000229` |
| generalization | `dm:OntoDM_000343` |
| predictive model specification | `dm:OntoDM_000228` |
| DM-dataset | `dm:OntoDM_000144` |

---

## Evaluation

As reported in the paper (version 1, including the CLUS use-case instances):

- **Metrics** — 856 classes, 480 individuals, maximum depth 20, average 9 / maximum 28 siblings;
  1,585 subclass axioms, 367 disjoint-class axioms, 506 class assertions, 5,826 annotation axioms;
  OWL-DL.
- **Ontology engineering practice** — assessed against OBO Foundry principles and general
  ontology-engineering criteria.
- **Competency questions** — formulated as SPARQL-DL queries, e.g. *"Which data mining tasks can be
  formulated on data of datatype X?"*, and answered over the reasoned ontology.

---

## Known limitations

- **Mixed IRIs and namespaces.** Besides `http://www.ontodm.com/OntoDM-core/`, some imported
  relations use legacy namespaces (e.g. `http://www.obofoundry.org/ro/ro.owl#`,
  `http://purl.org/obo/owl/OBO_REL#`); IRIs are opaque, so use `rdfs:label` for lookup.
- **Labels and definitions.** A few classes lack a label, and textual definitions are not yet
  complete; some labels contain spelling variants.
- **Obsolete classes.** Deprecated classes are kept under *ObsoleteClass* for backward compatibility.
- **Version.** The current file is version 2.0. Work on extending OntoDM-core to contemporary
  machine learning paradigms is ongoing.

Issues and pull requests are welcome.

---

## Related resources

- **OntoDT** — generic ontology of datatypes: <https://github.com/panovp/ontodt>
- **OntoDM-core on BioPortal**: <https://bioportal.bioontology.org/ontologies/ONTODM-CORE>
- **OBI** — Ontology for Biomedical Investigations: <https://obi-ontology.org/>
- **IAO** — Information Artifact Ontology: <https://github.com/information-artifact-ontology/IAO>
- **BFO** — Basic Formal Ontology: <https://basic-formal-ontology.org/>
- **OBO Foundry principles**: <https://obofoundry.org/principles/fp-000-summary.html>
- **ROBOT** — ontology tooling: <https://robot.obolibrary.org/>

---

## How to cite

If you use OntoDM-core, please cite:

> Panov, P., Soldatova, L., & Džeroski, S. (2014). **Ontology of core data mining entities.**
> *Data Mining and Knowledge Discovery*, 28(5–6), 1222–1265.
> <https://doi.org/10.1007/s10618-014-0363-0>

```bibtex
@article{Panov2014OntoDMcore,
  title   = {Ontology of core data mining entities},
  author  = {Panov, Pan{\v{c}}e and Soldatova, Larisa and D{\v{z}}eroski, Sa{\v{s}}o},
  journal = {Data Mining and Knowledge Discovery},
  volume  = {28},
  number  = {5--6},
  pages   = {1222--1265},
  year    = {2014},
  doi     = {10.1007/s10618-014-0363-0}
}
```

For the datatype layer, please also cite OntoDT:

> Panov, P., Soldatova, L. N., & Džeroski, S. (2016). **Generic ontology of datatypes.**
> *Information Sciences*, 329, 900–920. <https://doi.org/10.1016/j.ins.2015.08.006>

Earlier work:

> Panov, P., Džeroski, S., & Soldatova, L. N. (2008). **OntoDM: An ontology of data mining.**
> In *Proc. IEEE International Conference on Data Mining Workshops*, pp. 752–760.

> Panov, P. (2012). **A modular ontology of data mining.** Doctoral dissertation, Jožef Stefan
> International Postgraduate School, Ljubljana, Slovenia.

---

## Authors

- **Panče Panov** — Jožef Stefan Institute, Department of Knowledge Technologies, Ljubljana, Slovenia
  (creator, maintainer)
- **Larisa N. Soldatova** — Goldsmiths, University of London, UK
- **Sašo Džeroski** — Jožef Stefan Institute, Department of Knowledge Technologies, Ljubljana, Slovenia

Contributor: **Ana Kostovska**

---

## License

OntoDM-core is released under the
**[Creative Commons Attribution 4.0 International License (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/)**
— see [`LICENSE`](LICENSE). You are free to share and adapt the ontology for any purpose,
including commercially, provided you give appropriate credit (please cite the paper above) and
indicate if changes were made.

The licence is also declared in `OntoDM.owl` with a `dcterms:license` annotation. Terms imported
from other ontologies (BFO, RO, IAO, OBI — in `external.owl` and `external_OBI.owl`) remain under
the licences of their source ontologies.
