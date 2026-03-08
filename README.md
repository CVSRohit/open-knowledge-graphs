# Open Knowledge Graphs

A curated list of publicly available, large-scale knowledge graphs — organized by domain. Inspired by [public-apis](https://github.com/public-apis/public-apis).

Each entry includes node types, edge types, approximate scale, versioning cadence, and open access status.

---

## Contents

- [Biomedical](#biomedical)
- [Chemistry & Pharmacology](#chemistry--pharmacology)
- [Academic Literature](#academic-literature)
- [Patent & IP](#patent--ip)
- [Software & Dependencies](#software--dependencies)
- [Economics & Trade](#economics--trade)
- [Legal & Regulatory](#legal--regulatory)
- [Music](#music)
- [Food & Agriculture](#food--agriculture)
- [Ecology](#ecology)
- [Cybersecurity](#cybersecurity)
- [General Purpose](#general-purpose)
- [Meta-Lists & Catalogs](#meta-lists--catalogs)

---

## Biomedical

| Name | Node Types | Edge Types | Nodes | Edges | Versioning | Open Access |
|------|-----------|-----------|-------|-------|-----------|-------------|
| [Hetionet](https://het.io) | 11 (Gene, Disease, Compound, Anatomy, ...) | 24 | 47,031 | 2.25M | Static v1.0 | CC0 |
| [STRING](https://string-db.org) | 2+ (Protein, Organism) | 7 evidence channels | 12,535 genomes | Billions of associations | Major versions (v10–v12.5) | Yes (academic) |
| [BioGRID](https://thebiogrid.org) | 3 (Protein, Gene, Chemical) | 4 (PPI, genetic, chemical, PTM) | ~2.9M interactions | ~2.9M | Monthly numbered releases (20yr history) | Yes |
| [DisGeNET](https://disgenet.com) | 4 (Gene, Disease, lncRNA, miRNA) | 6 | ~22K entities | ~502K | Versioned v7–v25.4 | Partial (registration) |
| [PrimeKG](https://github.com/mims-harvard/PrimeKG) | 10 (Disease, Protein, Drug, Pathway, ...) | 30 | ~100K | ~4.05M | Harvard Dataverse snapshot | Yes |
| [Reactome](https://reactome.org) | ~10 (Protein, Reaction, Pathway, Complex, ...) | ~15 | ~14,800 reactions | Multi-million | Quarterly (archived since v57) | CC BY 4.0 |
| [OpenBioLink](https://github.com/OpenBioLink/OpenBioLink) | 7 | 28 | 180,992 | 4.56M | Versioned GitHub releases | Yes |
| [Monarch KG](https://monarchinitiative.org) | 6+ (Gene, Disease, Phenotype, Variant, ...) | Multiple | Millions | Millions | Monthly via ODK | CC0 / CC BY |
| [Gene Ontology](https://geneontology.org) | 3 ontologies + Gene Products | ~6 (is_a, part_of, regulates, ...) | ~45K GO terms | Millions of annotations | Monthly archives (20+ yr) | CC BY 4.0 |
| [SPOKE (UCSF)](https://spoke.ucsf.edu) | 21 | 55 | 27M | 53M | Weekly rebuild | API (dump on request) |
| [DRKG](https://github.com/gnn4dr/DRKG) | 13 | 107 | ~97K | ~5.87M | Single canonical release | Yes |
| [PharmGKB](https://www.pharmgkb.org) | ~5 (Drug, Gene, Variant, Disease, Pathway) | Multiple | ~715 drugs, 1,761 genes | Thousands | Monthly | Registration required |

---

## Chemistry & Pharmacology

| Name | Node Types | Edge Types | Nodes | Edges | Versioning | Open Access |
|------|-----------|-----------|-------|-------|-----------|-------------|
| [ChEMBL](https://www.ebi.ac.uk/chembl) | ~6 (Compound, Target, Assay, Document, ...) | Multiple | ~2.4M compounds, ~15K targets | ~20M bioactivity data points | Quarterly (35+ releases, v1–v34+) | CC BY-SA 3.0 |

---

## Academic Literature

| Name | Node Types | Edge Types | Nodes | Edges | Versioning | Open Access |
|------|-----------|-----------|-------|-------|-----------|-------------|
| [OpenAlex](https://openalex.org) | 7 (Work, Author, Institution, Source, Topic, Publisher, Funder) | `cites`, `authored_by`, `affiliated_with`, `has_concept`, ... | 500M+ entities | 26B+ triples | Monthly → Quarterly snapshots (named dates) | CC0 |
| [SemOpenAlex](https://semopenalex.org) | Same as OpenAlex + RDF layer | RDF triples over OpenAlex | 26B triples | 26B triples | Snapshot 2023-03-28 | CC0 |
| [DBLP](https://dblp.org) | Author, Paper, Venue | `authored_by`, `published_in`, `cites` | Millions | Millions | Continuous | Open |

---

## Patent & IP

| Name | Node Types | Edge Types | Nodes | Edges | Versioning | Open Access |
|------|-----------|-----------|-------|-------|-----------|-------------|
| [PatentsView](https://patentsview.org) | 6 (Patent, Inventor, Assignee, CPC class, Location, ...) | `inventor_wrote`, `assignee_owns`, `patent_cites_patent`, `patent_in_class`, ... | ~12M patents, ~4.5M inventors | ~80M citation pairs | Quarterly named releases | Public domain (USPTO) |

---

## Software & Dependencies

| Name | Node Types | Edge Types | Nodes | Edges | Versioning | Open Access |
|------|-----------|-----------|-------|-------|-----------|-------------|
| [Libraries.io](https://zenodo.org/records/3626071) | 5 (Package, Version, Repository, Package Manager, Contributor) | `version_depends_on`, `package_hosted_in`, `contributor_maintains`, ... | 2.7M projects, 11M versions | 100M+ declared deps | Quarterly (Zenodo) | CC BY 4.0 |
| [deps.dev (Google)](https://docs.deps.dev/bigquery/v1/) | Same as Libraries.io | Same | 5M packages, 50M versions | 4TB in BigQuery | Continuous BigQuery | CC BY 4.0 |

---

## Economics & Trade

| Name | Node Types | Edge Types | Nodes | Edges | Versioning | Open Access |
|------|-----------|-----------|-------|-------|-----------|-------------|
| [OEC / Harvard Atlas](https://atlas.hks.harvard.edu/data-downloads) | 4 (Country, Product, Industry, Year) | `country_exports_product`, `product_adjacent_to_product` (proximity), `country_trades_with` | ~200 countries, ~5K products | ~766K proximity pairs + annual bilateral flows | Annual releases (1970–present) | Partially open (Harvard Atlas: free; OEC full: paid) |
| [UN Comtrade / BACI](https://www.cepii.fr/CEPII/en/bdd_modele/bdd_modele_item.asp?id=37) | Country, Product (HS codes) | `exports`, `imports` | ~200 countries, ~5K HS6 products | Annual bilateral flows 1995–2023 | Annual (HS92–HS22 revisions) | Free with registration |

---

## Legal & Regulatory

| Name | Node Types | Edge Types | Nodes | Edges | Versioning | Open Access |
|------|-----------|-----------|-------|-------|-----------|-------------|
| [CELLAR / EUR-Lex](https://op.europa.eu/en/web/cellar) | 6 (Legislative Act, Court Decision, EuroVoc Concept, Article, Amending Act, ...) | `amends`, `repeals`, `implementedBy`, `cites`, `hasSubject`, ... | 4M+ documents, 6.8K EuroVoc concepts | Tens of millions | Daily updates (70yr history) | Open (CC BY 4.0 for EuroVoc) |
| [FIBO](https://spec.edmcouncil.org/fibo/) | 11+ (Financial instrument, Legal entity, Contract, Regulatory body, ...) | `issuedBy`, `regulatedBy`, `hasObligation`, `classifiedAs`, ... | ~2,436 OWL classes | Instance-dependent | Quarterly GitHub releases | CC BY 4.0 |
| [IRS Fact Graph](https://github.com/IRS-Public/fact-graph) | Tax fact types (Income, Deduction, Credit, FilingStatus, ...) | `dependsOn`, `computedFrom`, `conditionedOn`, `appliesIf` | IRC full coverage | Moderate | Annual | Apache 2.0 |
| [GDPRov](https://openscience.adaptcentre.ie/projects/CDMM/) | 9 (Data subject, Consent, Processing activity, Legal basis, ...) | `hasConsent`, `isBasedOn`, `processes`, `sharedWith`, ... | OWL2 ontology | Instance-dependent | Research releases | Yes |
| [CFR Semantic KG](https://dl.acm.org/doi/fullHtml/10.1145/3425192) | CFR section, Agency, Defined term, Obligation | `referencedBy`, `administeredBy`, `appliesTo`, `incorporatesByReference` | All 50 CFR titles | Not enumerated | Annual (research snapshot) | Academic paper |
| [EPA GHGRP](https://www.epa.gov/ghgreporting/data-sets) | 5 (Facility, Emission type, Gas, Industry sector, State) | `reportsUnder`, `emits`, `locatedIn`, `operatedBy` | ~8K facilities/year | Annual flows since 2010 | Annual | Public domain |

---

## Music

| Name | Node Types | Edge Types | Nodes | Edges | Versioning | Open Access |
|------|-----------|-----------|-------|-------|-----------|-------------|
| [MusicBrainz](https://musicbrainz.org/doc/MusicBrainz_Database) | 12 (Artist, Recording, Release, Work, Label, Event, Instrument, Place, ...) | Dozens (`artist_performed`, `member_of`, `influenced_by`, `release_on_label`, ...) | ~30M core entities | Tens of millions | Twice-weekly PostgreSQL dumps (schema v30) | CC0 / CC BY-NC-SA 3.0 |

---

## Food & Agriculture

| Name | Node Types | Edge Types | Nodes | Edges | Versioning | Open Access |
|------|-----------|-----------|-------|-------|-----------|-------------|
| [FoodKG](https://foodkg.github.io) | 6 (Recipe, Ingredient, Nutrient, FoodOn concept, Category, Cuisine) | `recipe_contains_ingredient`, `ingredient_has_nutrient`, `ingredient_is_a`, `subclass_of`, ... | ~1M recipes + 28K taxonomy terms | 67M RDF triples | Annual (USDA), versioned OWL (FoodOn) | CC BY 4.0 / Public domain |
| [FoodOn](https://foodon.org) | Food product classes, processes, organisms | OWL relations (is_a, part_of, derives_from, ...) | ~28K terms | — | Versioned OWL releases (GitHub) | CC BY 4.0 |

---

## Ecology

| Name | Node Types | Edge Types | Nodes | Edges | Versioning | Open Access |
|------|-----------|-----------|-------|-------|-----------|-------------|
| [GloBI](https://www.globalbioticinteractions.org) | ~2 (Species/Taxa) | ~25 (`predatorOf`, `parasiteOf`, `pollinates`, `mutualistOf`, `pathogenOf`, ...) | ~50K taxa | ~700K interactions | Zenodo DOI-citable versions | CC0 / CC BY |

---

## Cybersecurity

| Name | Node Types | Edge Types | Nodes | Edges | Versioning | Open Access |
|------|-----------|-----------|-------|-------|-----------|-------------|
| [SEPSES CVE/CWE/CPE](https://sepses.ifs.tuwien.ac.at) | 5 (CVE, CWE, CPE, CVSS, CAPEC) | `cve_has_weakness`, `cve_affects_product`, `cwe_enables_attack_pattern`, `cwe_parent_of`, ... | ~250K CVEs, ~900 CWEs, ~750K CPEs | Millions | Every 2h (CVE), daily (CPE), annual (CWE/CAPEC) | Apache 2.0 |
| [MITRE ATT&CK (STIX)](https://attack.mitre.org) | 6 (Technique, Group, Software, Mitigation, Campaign, Tactic) | `uses`, `mitigates`, `subtechnique_of`, `classified_as` | ~1.7K nodes | ~20K edges | STIX timestamps per entry | CC BY 4.0 |

---

## General Purpose

| Name | Node Types | Edge Types | Nodes | Edges | Versioning | Open Access |
|------|-----------|-----------|-------|-------|-----------|-------------|
| [Wikidata](https://www.wikidata.org/wiki/Wikidata:Database_download) | Hundreds of classes via `instance_of` | ~10K distinct properties | 115M items | 1.65B statements | Weekly dumps + full revision history (Wikidated 1.0) | CC0 |
| [DBpedia](https://wiki.dbpedia.org) | Wikipedia entity types | ~1,400 | Millions | Billions | Annual chapter releases | CC BY-SA |
| [Freebase](https://developers.google.com/freebase) | ~1,500 types | ~35K | 1.9B facts | — | Archived (no longer updated) | CC BY |
| [YAGO](https://yago-knowledge.org) | Person, Location, Organization, Event, Artifact | ~100 | ~50M entities | ~2B facts | Versioned (YAGO 4.5) | CC BY 3.0 |
| [ConceptNet](https://conceptnet.io) | Word/phrase nodes | 36 relation types | 8M nodes | 21M edges | Versioned (v5.7+) | CC BY-SA 4.0 |
| [GDELT GKG 2.0](https://www.gdeltproject.org) | 10+ (Person, Organization, Location, Theme, Event, ...) | `person_in_event`, `org_in_event`, `event_has_theme`, ... | 1.5B entities | Billions (annual ~2.5TB) | 15-minute timestamped files (1979–present) | Open |

---

## Meta-Lists & Catalogs

Curated directories of open knowledge graphs — useful for finding additional candidates.

| Name | # KGs | Best For | URL |
|------|-------|---------|-----|
| **LOD Cloud** | 1,358 | Broadest index across all domains; machine-readable JSON dump | [lod-cloud.net](https://lod-cloud.net) |
| **PyKEEN Datasets** | 42 | Structured metadata: entity/relation/triple counts, train/test splits | [pykeen.readthedocs.io/datasets](https://pykeen.readthedocs.io/en/stable/reference/datasets.html) |
| **awesome-biomedical-knowledge-graphs** | 85 | Biomedical only; Python package (`kgw`) for programmatic download | [robert-haas.github.io/awesome-biomedical-knowledge-graphs](https://robert-haas.github.io/awesome-biomedical-knowledge-graphs/) |
| **OGB (Stanford SNAP)** | 3 KG-specific | Large-scale benchmarks with live leaderboards | [ogb.stanford.edu](https://ogb.stanford.edu) |
| **Awesome KG Reasoning (LIANGKE23)** | ~65 | Separates static vs. temporal KGs with per-dataset size tables | [github.com/LIANGKE23/Awesome-Knowledge-Graph-Reasoning](https://github.com/LIANGKE23/Awesome-Knowledge-Graph-Reasoning) |
| **KGQA Leaderboard** | 40+ QA benchmarks | Maps QA datasets to underlying KGs with model scores | [github.com/KGQA/leaderboard](https://github.com/KGQA/leaderboard) |
| **ELIXIR FAIR Cookbook** | ~8 life science KGs | License-aware; explicit FAIR metadata per graph | [faircookbook.elixir-europe.org](https://faircookbook.elixir-europe.org/content/recipes/introduction/public-kg-resource-integration.html) |
| **totogo/awesome-knowledge-graph** | ~20 named KGs | General starting directory | [github.com/totogo/awesome-knowledge-graph](https://github.com/totogo/awesome-knowledge-graph) |

---

## Contributing

Additions welcome. For each entry please include: name, domain, node types, edge types, approximate scale, versioning cadence, and open access status.
