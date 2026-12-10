# gUFO-IDNA

A gUFO specification ontology. Namespace `https://hiltonroscoe.com/ns/gufo/idna#`. Turtle prefix `idna`.

The gate is `com.hiltonroscoe.gufo:gufo-harness`. This repository does not vendor gUFO or the gUFO shapes. `Bundled.gufoOntology()` and `Bundled.gufoShapes()` supply them. Manifest and registry terms are `https://hiltonroscoe.com/ns/gufo/coverage#`, prefix `cov`, from `com.hiltonroscoe.gufo:gufo-coverage`. Clause and coverage individuals stay in this namespace. The spine declares `cov:clauseNumber` and does not import the vocabulary. Glossary generation, content-model automata, and infoset lowering are not part of the harness. Add them here only when this specification needs them.


## Edition

IDNA2008 (RFC 5890, RFC 5891, RFC 5892, RFC 5893, and RFC 5894, August 2010), RFC 3492 (March 2003), and UTS #46 revision 36, dated 2026-08-31, Unicode 18.0.0. The pinned copies are the `.txt` files and `references/tr46-36.html`. The undated UTS #46 URL is not the pin. No corrigendum of these editions is pinned.

The spine cites UAX #15 and UAX #9 at the editions the August 2010 RFCs name. Those are not the modeled revisions (UAX #15 revision 58, 2026-08-12; UAX #9 revision 52, 2026-09-01), so neither ontology is imported. Unicode 5.2.0, Unicode 18.0.0, UAX #44, the DNS RFCs, ASCII, and the IDNA2003 cluster are citations, not imports.

The gate re-extracts each `.html`, `.htm`, `.xhtml`, `.xml`, and `.txt` file in `references/` and compares it with `ontology/extracted-manifest.txt` and `ontology/provisions.tsv`. `gufo-harness-html` is already a test dependency. A PDF edition adds `com.hiltonroscoe.gufo:gufo-harness-pdf` and is not part of that comparison.


```powershell
.\ci\gate.ps1
```

The gate is the OWL 2 DL profile, HermiT consistency and coherence, gUFO SHACL, the use-rules audit, the competency catalog, and a coverage entry for every leaf. `cq/foundational-cq.ttl` and `cq/idna-cq.ttl` are the question list. A negative is an inconsistency probe or an asserted `owl:disjointWith`. A phase passes only when all of them pass. The sibling checkout `../gufo-markup` supplies the markup import.

Definitions in the Turtle are original wording. `idna:specQuote` is declared and unused.

When the gate fails, use `skills/ontology-inconsistency-triage/`. Fix a modeling error. Stop when the specification text does not force the reading.


```
references/                    pinned RFC text and UTS #46 revision 36 (PDF files are gitignored)
ontology/foundational.ttl      Phase 1 spine. Imports gUFO and markup. No domain class
ontology/foundational-abox.ttl pinned publications and T4 citations
ontology/references.ttl        T2 citation records. Not a reasoned module
ontology/idna.ttl              Phase 2. Labels, protocol, Punycode, derived values, UTS #46
ontology/idna-abox.ttl         examples for the competency questions
ontology/clauses.ttl           leaf manifest
ontology/coverage.ttl          one Coverage- entry per leaf
ontology/extracted-manifest.txt  re-extraction of references/
ontology/provisions.tsv        requirement rows from that extraction
cq/                            competency-question catalogs the gate executes
docs/clause-map.md             clause to phase map
tests are under src/test/java
skills/ontology-inconsistency-triage/
skills/ontologize-spec/
ci/gate.ps1
```

The spine declares no domain class. Do not fill it with a `gufo:Kind` of `gufo:Object`. For each construct that also exists in another ontology, the module comment records import, subclass, alignment, citation, or a shared third ontology before the axiom. Modules of this specification import the spine. Do not add classes to another specification's namespace.

Each later phase is one module, one A-box, one catalog, and one gate test. A normative production is encoded, or recorded with a rationale that names an expressivity limit.
