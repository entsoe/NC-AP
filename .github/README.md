# ENTSO-E Network Code Application Profile Library (NC-AP)

This repository holds the machine-readable **Application Profiles (AP)** for the ENTSO-E **Network Code Profiles (NCP)**. Each profile consists of:

- a **vocabulary** in RDF Schema (RDFS): classes, attributes, datatypes and multiplicities;
- **constraints** in the Shapes Constraint Language (SHACL): the rules a dataset must satisfy;
- a **profile descriptor** in the W3C Profiles Vocabulary (PROF), which ties the profile to its vocabulary, constraints, validation rules and specification.

The artefacts are derived from the UML information model and are published on the [ENTSO-E CGMES Library](https://www.entsoe.eu/data/cim/cim-for-grid-models-exchange/#_Network_Code__NC__profiles) under *Application Profiles Library*. The CGMES profiles are kept in a separate repository, [entsoe/application-profiles-library](https://github.com/entsoe/application-profiles-library).

**Contents:** [Introduction](#introduction) · [RDFS](#rdf-schemas-rdfs) · [SHACL](#constraints-shacl) · [PROF](#profile-descriptors-prof) · [Feedback and contributing](#feedback-and-contributing) · [Licence](#licence)

---

## Introduction

### Repository layout

```
NCP/
├── RDFS/   <Profile>-AP-Voc-RDFS2020.rdf                      vocabularies
├── SHACL/  <Profile>-AP-Con-Simple-SHACL.ttl                  generated from the RDFS
│           <Profile>-AP-Con-Complex-SHACL.ttl                 written by experts
│           NC-AP-Con-*-SHACL.ttl                              shared by all NC profiles
│           Validation/<Profile>-AP-Con-Validation-SHACL.ttl   validation rules
└── PROF/   <Profile>-AP-RDFS2020.rdf                          profile descriptors
```

Each GitHub release attaches a zip of the whole library (`Application_Profiles_<tag>.zip`).

### Profiles

| Profile | Keyword | Vocabulary version |
|---|---|---|
| Assessed Element | AE | 2.4.1 |
| Availability Schedule | AS | 2.4.0 |
| Contingency | CO | 2.3.5 |
| Dataset Metadata | DM | 3.0.2 |
| Equipment Reliability | ER | 2.5.0 |
| Grid Disturbance | GD | 2.2.5 |
| Impact Assessment Matrix | IAM | 2.4.1 |
| Monitoring Area | MA | 2.3.4 |
| Object Registry | OR | 3.0.0 |
| Power Schedule | PS | 2.5.0 |
| Power System Project | PSP | 2.3.5 |
| Remedial Action | RA | 2.5.0 |
| Remedial Action Schedule | RAS | 2.4.1 |
| Security Analysis Result | SAR | 2.5.1 |
| Sensitivity Matrix | SM | 2.3.4 |
| State Instruction Schedule | SIS | 2.5.0 |
| Steady State Hypothesis Schedule | SHS | 1.1.1 |
| Steady State Instruction | SSI | 2.5.0 |

Versions are taken from `owl:versionInfo` in each vocabulary header. If this table and a header disagree, the header is correct.

### Standards

The NC profiles build on the Common Information Model (CIM) defined in IEC 61970-301. The vocabularies are serialised as CIM RDF Schema according to IEC 61970-501:2006 (Ed1), and datasets are exchanged in the CIMXML format of IEC 61970-552:2016. Current implementations deviate from these standards in places. The deviations are documented in the latest RDF-Syntax User Guide on the [CGMES Library](https://www.entsoe.eu/data/cim/cim-for-grid-models-exchange/#_ENTSO_E_CGMES_Extension_and_Profile).

### Versions and file names

File names are meant for people to read. **Do not parse them for metadata.** Tools should read the version fields in each artefact's header instead (`owl:versionInfo`, `owl:versionIRI`, `dcterms:conformsTo`, `dcat:isVersionOf`, …) and use the PROF descriptors.

File names on `main` deliberately contain no version number. Git tracks a file's history by its path, so a new version under the same name shows up as a readable diff, and proposed changes can be reviewed and merged normally. Released versions are available as [tags and releases](https://github.com/entsoe/NC-AP/releases).

### `dcterms:` prefix

All artefacts (RDFS, SHACL and PROF) use the prefix `dcterms:` for Dublin Core terms (`http://purl.org/dc/terms/`). Earlier releases used `dct:` for the same namespace. Only the prefix changed: RDF tools treat the two as identical, but text-based tooling that matches on `dct:` has to be updated. `dcterms:` is the prefix used by DCAT and most other W3C specifications.

---

## RDF Schemas (RDFS)

The vocabularies are in [`NCP/RDFS`](../NCP/RDFS), one file per profile, with names ending in `-Voc-RDFS2020.rdf`. RDFS2020 is ENTSO-E's augmented export of the CIM RDF Schema of IEC 61970-501:2006 (Ed1). The RDF-Syntax User Guide describes the RDFS variants.

### What the RDFS holds

The RDFS is the **single source of truth for the structure** of a profile:

- which classes exist and which attributes each class has;
- which class each attribute belongs to (`rdfs:domain` or `schema:domainIncludes`, see below);
- each attribute's datatype (`cims:dataType`) and multiplicity (`cims:multiplicity`).

The files are flat RDF/XML: one `rdf:Description` per class or attribute, with no nesting and no blank nodes.

The Simple SHACL (see [Constraints](#constraints-shacl)) is generated automatically from these files. **Structural information must therefore stay in the RDFS.** If a class, attribute or multiplicity were removed from the RDFS and only expressed in SHACL, the generator would no longer produce it. The same goes for any other tool that builds a schema from the vocabulary.

### How attributes are linked to classes

Which predicate is used depends on who owns the term:

| Case | Predicate | Example |
|---|---|---|
| Term in a CIM-community namespace (IEC CIM `cim.ucaiug.io`, or the ENTSO-E/CIM4.eu extensions `cim4.eu`), even on an external class | `rdfs:domain` | `dcatcim:preferredVersion rdfs:domain dcat:Dataset` |
| Reused external term on a class **of the same vocabulary** | `rdfs:domain` | `dcat:keyword` on `dcat:Dataset`; `rdf:subject` on `rdf:Statement` |
| Reused external term on a **foreign** class | `schema:domainIncludes` | `dcterms:accessRights` on `dcat:Dataset` |
| Exception: the owning vocabulary already declares a different domain | `schema:domainIncludes` | `dcat:startDate` / `dcat:endDate` (DCAT declares `rdfs:domain dcterms:PeriodOfTime`) |

The rule of thumb is to assert `rdfs:domain` only where it matches, or at least cannot contradict, what the owning vocabulary declares. `rdfs:domain` causes inferences: `dcterms:title rdfs:domain dcat:Dataset` would make every resource with a title a `dcat:Dataset`. Asserting it on a term the profile does not own is known as ontology hijacking. `schema:domainIncludes` records "expected on this class" without that side effect. Background: [application-profiles-library#92](https://github.com/entsoe/application-profiles-library/issues/92).

> [!IMPORTANT]
> **Breaking change for tooling driven by `rdfs:domain`.** Reused external terms on foreign classes are now linked with `schema:domainIncludes`. Tools that work out which attributes belong to a class must read **both** predicates. The `https://schema.org/` namespace is declared on the root `rdf:RDF` element.

<details>
<summary>Example from the Dataset Metadata vocabulary (<code>DatasetMetadata-AP-Voc-RDFS2020.rdf</code>)</summary>

```xml
<!-- reused term, same-vocabulary class: rdfs:domain restates the owner -->
<rdf:Description rdf:about="http://www.w3.org/ns/dcat#keyword">
  <cims:dataType rdf:resource="#String"/>
  <rdfs:domain rdf:resource="http://www.w3.org/ns/dcat#Dataset"/>
  <cims:multiplicity rdf:resource="http://iec.ch/TC57/1999/rdf-schema-extensions-19990926#M:0..n"/>
  <cims:stereotype>dcat</cims:stereotype>
  <rdf:type rdf:resource="http://www.w3.org/1999/02/22-rdf-syntax-ns#Property"/>
</rdf:Description>

<!-- reused term, foreign class: schema:domainIncludes, no inference -->
<rdf:Description rdf:about="http://purl.org/dc/terms/accessRights">
  <cims:dataType rdf:resource="#URI"/>
  <schema:domainIncludes rdf:resource="http://www.w3.org/ns/dcat#Dataset"/>
  <cims:multiplicity rdf:resource="http://iec.ch/TC57/1999/rdf-schema-extensions-19990926#M:0..1"/>
  <cims:stereotype>dcterms</cims:stereotype>
  <rdf:type rdf:resource="http://www.w3.org/1999/02/22-rdf-syntax-ns#Property"/>
</rdf:Description>

<!-- term in a CIM-community namespace: rdfs:domain -->
<rdf:Description rdf:about="https://cim4.eu/ns/Metadata-European#usedSettings">
  <cims:dataType rdf:resource="#URI"/>
  <rdfs:domain rdf:resource="http://www.w3.org/ns/dcat#Dataset"/>
  <rdf:type rdf:resource="http://www.w3.org/1999/02/22-rdf-syntax-ns#Property"/>
</rdf:Description>
```
</details>

---

## Constraints (SHACL)

The constraints are in [`NCP/SHACL`](../NCP/SHACL), published in Turtle. SHACL covers only what the RDFS cannot express.

| File | Contents |
|---|---|
| `<Profile>-AP-Con-Simple-SHACL.ttl` | Generated automatically from the RDFS: cardinality and datatype checks. |
| `<Profile>-AP-Con-Complex-SHACL.ttl` | Written by experts: value ranges, conditional and cross-attribute rules, cross-profile checks. Rules come from the class and attribute descriptions and the profile specifications; many use SHACL-SPARQL. |
| `DatasetMetadata-AP-Con-SHACL.ttl` | Simple and complex rules for Dataset Metadata in one file. |
| `NC-AP-Con-*-SHACL.ttl` | Shared by all NC profiles: prefix declarations, class counts, common rules, `IdentifiedObject` string lengths. |
| `Validation/<Profile>-AP-Con-Validation-SHACL.ttl` | Validation rules (`owl:versionIRI` under `https://ap-val.cim4.eu/`). |

OCL constraints are no longer provided or maintained.

---

## Profile descriptors (PROF)

The descriptors in [`NCP/PROF`](../NCP/PROF) use the [W3C Profiles Vocabulary](https://www.w3.org/TR/dx-prof/). Each one lists a profile's resources and the role each plays: vocabulary, constraints, validation or specification. Tools that need to find the right files for a dataset should start here.

### Finding the constraints for a dataset

A dataset states which profile it conforms to in its `dcat:Dataset` header:

```xml
<dcat:Dataset rdf:about="urn:uuid:...">
  <dcterms:conformsTo rdf:resource="https://ap.cim4.eu/AssessedElement/2.4"/>
</dcat:Dataset>
```

The descriptor for that profile ([`AssessedElement-AP-RDFS2020.rdf`](../NCP/PROF/AssessedElement-AP-RDFS2020.rdf)) lists:

```
https://ap.cim4.eu/AssessedElement
  ├─ role: vocabulary     → AssessedElement-AP-Voc-RDFS2020.rdf
  ├─ role: constraints    → AssessedElement-AP-Con-Simple-SHACL.ttl
  ├─ role: constraints    → AssessedElement-AP-Con-Complex-SHACL.ttl
  ├─ role: constraints    → NC-AP-Con-*-SHACL.ttl, DatasetMetadata-AP-Con-SHACL.ttl
  ├─ role: validation     → AssessedElement-AP-Con-Validation-SHACL.ttl
  └─ role: specification  → AssessedElement_Profile_Specification.pdf
```

Every constraint resource has a URI (e.g. `https://ap-con.cim4.eu/AssessedElement-Simple/2.4`), and the matching SHACL file declares the same URI as its `owl:versionIRI`:

```turtle
ae:Ontology rdf:type owl:Ontology ;
    owl:versionIRI  <https://ap-con.cim4.eu/AssessedElement-Simple/2.4> ;
    owl:versionInfo "2.4.0"@en .
```

There are two ways to find the SHACL files that apply:

1. **Through PROF:** follow the `hasArtifact` URL of each constraint resource.
2. **Through SHACL headers:** load all SHACL files, read their `owl:versionIRI`, and keep those that match the constraint URIs in the descriptor.

---

## Feedback and contributing

- **Bugs and questions:** [open an issue](https://github.com/entsoe/NC-AP/issues) and attach your import or validation log where relevant. You can also email [cim@entsoe.eu](mailto:cim@entsoe.eu).
- **Contributing:** read [CONTRIBUTING](CONTRIBUTING.adoc) (contributions require a DCO sign-off) and the [Code of Conduct](CODE_OF_CONDUCT.md). See [BRANCHING_RELEASE_STRATEGY](BRANCHING_RELEASE_STRATEGY.adoc) for branches and releases.
- **Maintainers and roles:** see [MAINTAINERS](MAINTAINERS.adoc). All contributors are listed on the [contributors page](https://github.com/entsoe/NC-AP/graphs/contributors).
- **Security:** see [SECURITY](SECURITY.md).

Enhanced versions of earlier releases can be generated on request.

## Licence

Apache License 2.0. See [LICENSE](../LICENSE.txt) and [NOTICE](../NOTICE.txt).
