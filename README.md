# MOD – Metadata for Ontology Description and Publication

[![Release](https://img.shields.io/github/v/release/FAIR-IMPACT/MOD)](https://github.com/FAIR-IMPACT/MOD/releases/latest)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)
[![w3id](https://img.shields.io/badge/w3id-https%3A%2F%2Fw3id.org%2Fmod-blue)](https://w3id.org/mod)
[![OWL 2 DL](https://img.shields.io/badge/OWL%202-DL-green)](https://www.w3.org/TR/owl2-overview/)

**MOD** is an OWL ontology and application profile for describing and publishing **semantic artefacts**: ontologies, thesauri, terminologies, controlled vocabularies, taxonomies, schemas, and other knowledge organisation systems. It also describes the **catalogues** that host semantic artefacts (repositories, libraries, registries, portals) and their records, distributions and services.

MOD is designed as an extension of [W3C DCAT](https://www.w3.org/TR/vocab-dcat-2/). It reuses properties from about twenty standard metadata vocabularies instead of reinventing them, so that a semantic artefact can be described in a FAIR, interoperable and machine-actionable way.

| | |
|---|---|
| **Ontology IRI** | `https://w3id.org/mod` (namespace `https://w3id.org/mod#`, prefix `mod:`) |
| **Current version** | **3.4.0**, `https://w3id.org/mod/3.4` (2026-12-05) |
| **Formats** | Turtle ([`mod.ttl`](mod.ttl)), RDF/XML ([`versions/3.4/mod-v3.4.owl`](versions/3.4/mod-v3.4.owl)) |
| **Documentation** | <https://fair-impact.github.io/MOD/index-en.html> |
| **Licence** | [CC BY 4.0](LICENSE) |
| **Languages** | Labels and definitions in English, French and Spanish |

## Why MOD?

Semantic artefact catalogues and their users need rich, consistent metadata to search, discover, identify, select and assess the FAIRness of semantic artefacts. MOD provides:

* **A single, aligned model.** Every property comes from a reference vocabulary (DCAT, Dublin Core, PROV, PAV, schema.org, FOAF, VoID, DOAP, SKOS, OWL, ADMS, VANN, Creative Commons, IDOT, SD, etc.) or is defined in the MOD namespace when nothing suitable exists. Reuses are made explicit with `dcterms:relation`.
* **DCAT compliance.** `mod:SemanticArtefact`, `mod:SemanticArtefactDistribution`, `mod:SemanticArtefactCatalog`, `mod:SemanticArtefactCatalogRecord` and `mod:SemanticArtefactService` specialise the corresponding DCAT classes.
* **Controlled values.** Since MOD 3.4, most value lists are MOD individuals or reference vocabularies, aligned with the [OntoPortal](https://ontoportal.org) metadata model. MOD also describes 130 semantic artefact catalogues.
* **A clean OWL 2 DL ontology.** Each property has exactly one OWL kind and consistent domains and ranges. The ontology is consistent with HermiT and has no unsatisfiable class.

## Model overview

MOD 3.4 contains 50 classes (17 in the MOD namespace), 208 properties (69 in the MOD namespace) and about 400 individuals.

**DCAT-based classes**

| Class | Specialises |
|---|---|
| `mod:SemanticArtefact` | `dcat:Resource` |
| `mod:SemanticArtefactDistribution` | `dcat:Distribution`, `adms:AssetDistribution` |
| `mod:SemanticArtefactCatalog` | `dcat:Catalog` |
| `mod:SemanticArtefactCatalogRecord` | `dcat:CatalogRecord` |
| `mod:SemanticArtefactService` | `dcat:DataService` |

**Descriptive classes and value lists**

| Class or vocabulary | Used with | Values |
|---|---|---|
| `mod:FormalityLevel` | `mod:hasFormalityLevel` | 14 [NKOS KOS Types](https://nkos.dublincore.org/nkostype/) plus `mod:Schema` |
| `mod:Syntax` | `mod:hasSyntax` | 13 W3C formats plus the OBO format |
| `mod:RepresentationLanguage` (datatype) | `mod:hasRepresentationLanguage` | OWL (DL, Lite, Full), RDF-S, SKOS, OBO, UMLS, TDV5, DAML-OIL |
| `mod:SemanticArtefactType` | `dcterms:type` | application, core, domain, task, upper level ontology |
| `mod:SemanticArtefactTask` | `mod:designedForTask` | e.g. annotation, configuration, integration, search |
| `mod:KnowledgeRepresentationParadigm` | `dcterms:conformsTo` | description logics, first-order logic, frames, knowledge graph, SKOS model |
| `mod:EngineeringMethodology` | `mod:usedEngineeringMethodology` | LOT, SAMOD, XD, NeOn, METHONTOLOGY, OBO principles, DILIGENT, UPON |
| `mod:SemanticArtefactEngineeringTool` | `pav:createdWith` | 14 tools: Protégé, WebProtégé, VocBench, TopBraid Composer, OWL API, Chowlk, … |
| `mod:SemanticArtefactCatalogueTechnology` | `mod:catalogueTechnology` | 20 catalogue technologies (OntoPortal, Skosmos, OLS, ShowVoc, …) |
| `mod:SemanticArtefactCatalog` individuals | `schema:includedInDataCatalog` | 130 catalogues from the FAIR-IMPACT review |
| `mod:Status` (datatype) | `mod:status` | alpha, beta, production, retired |
| [SPDX licences](https://spdx.org/licenses/) | `dcterms:license` | 18 content and software licences |
| [EU access rights](http://publications.europa.eu/resource/authority/access-right) | `dcterms:accessRights` | public, restricted, non-public |
| [DCMI CLD frequencies](http://purl.org/cld/freq/) | `dcterms:accrualPeriodicity` | 17 frequencies |
| [Lexvo ISO 639-1](http://lexvo.org/) | `dcterms:language` | 35 languages |

Other MOD classes are `mod:Group`, `mod:Evaluation` and `mod:FairAssessment`. The system properties (`mod:prefLabelProperty`, `mod:definitionProperty`, `mod:synonymProperty`, …) take their values from enumerated lists of property IRIs.

![MOD 3.2 properties](figures/MOD3.2_all_properties.png)

## Getting MOD

`https://w3id.org/mod` supports content negotiation:

```sh
curl -L -H "Accept: text/turtle"         https://w3id.org/mod       # latest version, Turtle
curl -L -H "Accept: application/rdf+xml" https://w3id.org/mod       # latest version, RDF/XML
curl -L -H "Accept: text/turtle"         https://w3id.org/mod/3.3   # a specific version
```

A browser is redirected to the HTML documentation.

## Repository content

| Path | Content |
|---|---|
| [`mod.ttl`](mod.ttl) | The MOD ontology, current development version |
| [`versions/`](versions) | Archived releases in Turtle and RDF/XML (1.2.x, 1.4.0, 2.0, 3.0, 3.2, 3.3, 3.4) |
| [`profile.ttl`](profile.ttl) | Profile description of the MOD DCAT profile (W3C [Profiles Vocabulary](https://www.w3.org/TR/dx-prof/)) |
| [`validator.ttl`](validator.ttl) | SHACL shapes for the MOD DCAT profile (minimal metadata for ontologies and vocabularies) |
| [`resources/`](resources) | Local copies of the source vocabularies reused by MOD |
| [`figures/`](figures) | Diagrams of the successive MOD versions |

## Versions

| Version | Date | Highlights |
|---|---|---|
| [**3.4**](https://github.com/FAIR-IMPACT/MOD/releases/tag/v3.4) | 2026-12-05 | End of the OMV legacy: value lists as MOD individuals or reference vocabularies aligned with OntoPortal (NKOS KOS Types, W3C formats, SPDX, EU access rights, DCMI CLD, Lexvo), engineering tools and methodologies, 130 semantic artefact catalogues and their technologies |
| [3.3](https://github.com/FAIR-IMPACT/MOD/releases/tag/v3.3) | 2026-12-04 | OWL 2 DL clean-up: one OWL kind per property, fixed domains and ranges, `dcam:domainIncludes`/`rangeIncludes`, disjointness, new file organisation |
| [3.2](https://github.com/FAIR-IMPACT/MOD/releases/tag/v3.2) | 2024-06-29 | Description of `mod:SemanticArtefactCatalog`, new properties for catalogues and semantic artefacts, new versioning file organisation |
| [3.0](https://github.com/FAIR-IMPACT/MOD/releases/tag/v3.0) | 2024-02-29 | MOD as an extension of DCAT 2, developed in FAIR-IMPACT ([milestone M4.3](https://doi.org/10.5281/zenodo.10725304)); design issues in the [Discussions](https://github.com/FAIR-IMPACT/MOD/discussions) |
| 2.0 | 2021-12-06 | w3id IRIs; DOOR, OMV and VOAF properties integrated in the MOD namespace; DCAT 2 compliance; presented at the 16th RDA plenary and at the FAIRsFAIR workshop |
| 1.4 | 2018-08-02 | Stable version used to implement the AgroPortal metadata model (`https://www.isibang.ac.in/ns/mod/1.4/`) |
| 1.2 | 2017-07-06 | Presented at MTSR 2017 (`https://www.isibang.ac.in/ns/mod/1.2/`) |
| 1.1 | 2016-09-02 | `https://www.isibang.ac.in/ns/mod/1.1/` |
| 1.0 | 2015-08-05 | First version, presented at DC-2015 (`https://www.isibang.ac.in/ns/mod/1.0/`) |

Every version since 2.0 has a version IRI `https://w3id.org/mod/X.Y`. The detailed history is in [`vann:changes`](mod.ttl) and in the [commit history](https://github.com/FAIR-IMPACT/MOD/commits/main/mod.ttl).

## How to cite

If you use MOD, please cite:

> Dutta, B., Toulet, A., Emonet, V., & Jonquet, C. (2017). New Generation Metadata Vocabulary for Ontology Description and Publication. In *Metadata and Semantic Research (MTSR 2017)*, Communications in Computer and Information Science, vol. 755. Springer. <https://doi.org/10.1007/978-3-319-70863-8_17>

## References

* Dutta, B., Nandini, D., & Shahi, G. K. (2015). MOD: Metadata for Ontology Description and Publication. *International Conference on Dublin Core and Metadata Applications (DC-2015)*, 1–9. <https://dcpapers.dublincore.org/pubs/article/view/3758>
* Dutta, B., Toulet, A., Emonet, V., & Jonquet, C. (2017). New Generation Metadata Vocabulary for Ontology Description and Publication. *MTSR 2017*, CCIS 755. <https://doi.org/10.1007/978-3-319-70863-8_17>
* Jonquet, C., Toulet, A., Dutta, B., & Emonet, V. (2018). Harnessing the Power of Unified Metadata in an Ontology Repository: The Case of AgroPortal. *Journal on Data Semantics*, 7(4), 191–221. <https://doi.org/10.1007/s13740-018-0091-5>
* Cox, S. J. D., Gonzalez-Beltran, A. N., Magagna, B., & Marinescu, M.-C. (2021). Ten simple rules for making a vocabulary FAIR. *PLOS Computational Biology*, 17(6). <https://doi.org/10.1371/journal.pcbi.1009041>
* Amdouni, E., Bouazzouni, S., & Jonquet, C. (2022). O'FAIRe: Ontology FAIRness Evaluator in the AgroPortal Semantic Resource Repository. *The Semantic Web: ESWC 2022 Satellite Events*, LNCS. <https://doi.org/10.1007/978-3-031-11609-4_17>
* Jonquet, C., Graybeal, J., Bouazzouni, S., et al. (2023). Ontology Repositories and Semantic Artefact Catalogues with the OntoPortal Technology. *The Semantic Web – ISWC 2023*, LNCS. <https://doi.org/10.1007/978-3-031-47243-5_3>
* Gonzalez-Beltran, A., & Wilson, A. (2024). M4.3 – Specification of semantic artefact description. FAIR-IMPACT. <https://doi.org/10.5281/zenodo.10725304>

## Uses and related work

* **OntoPortal.** MOD is the reference metadata model of the [OntoPortal](https://ontoportal.org) technology. It is used by [AgroPortal](https://agroportal.eu) (since MOD 1.4) and the other OntoPortal portals (EcoPortal, EarthPortal, BiodivPortal, …), and it is endorsed by the OntoPortal Alliance.
* **FAIRsFAIR.** MOD 2 is the baseline of the FAIRsFAIR semantic artefact minimum metadata profile.
* **FAIR-IMPACT.** MOD 3 was developed within the Horizon Europe FAIR-IMPACT project (WP4, "Metadata and ontologies").
* **RDA.** MOD is discussed in the [RDA Vocabulary Services Interest Group](https://www.rd-alliance.org/groups/vocabulary-services-interest-group.html).
* MOD originates from [OMV](https://omv2.sourceforge.net) (Ontology Metadata Vocabulary) and also integrates properties from DOOR and VOAF.

## Contributing

Questions, bugs and proposals are welcome as [issues](https://github.com/FAIR-IMPACT/MOD/issues) or in the [Discussions](https://github.com/FAIR-IMPACT/MOD/discussions). See [CONTRIBUTING.md](CONTRIBUTING.md).

## Team

**Creators**
* Clement Jonquet ([ORCID](https://orcid.org/0000-0002-2404-1582), [@jonquet](https://github.com/jonquet)), INRAE and University of Montpellier – <clement.jonquet@inrae.fr>
* Biswanath Dutta ([ORCID](https://orcid.org/0000-0003-3059-8202), [@biswanathdutta](https://github.com/biswanathdutta)), Indian Statistical Institute – <bisu@drtc.isibang.ac.in>

**Contributors**
Alejandra Gonzalez-Beltran ([@agbeltran](https://github.com/agbeltran)), Antony Wilson ([@antony-wilson](https://github.com/antony-wilson)), Anne Toulet, Yann Le Franc, Luiz Bonino, Udaya Varadarajan.

## Funding

MOD has been supported by the Indian Statistical Institute, the University of Montpellier, the French National Research Agency (ANR-10-LABX-20, ANR-11-BINF-0002, ANR-19-DATA-0019) and the European Union (Marie Skłodowska-Curie grant No 701771, H2020 FAIRsFAIR No 831558, Horizon Europe FAIR-IMPACT No 101057344).

## Licence

MOD is distributed under the [Creative Commons Attribution 4.0 International](LICENSE) licence.
