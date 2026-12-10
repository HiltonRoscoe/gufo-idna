# Clause-to-phase map

IDNA2008 (RFC 5890, RFC 5891, RFC 5892, RFC 5893, and RFC 5894, August 2010), RFC 3492 (March 2003), and Unicode Technical Standard #46, Unicode IDNA Compatibility Processing, revision 36, dated 2026-08-31, Unicode 18.0.0.

Pinned copies:

- `references/rfc5890.txt`, `references/rfc5891.txt`, `references/rfc5892.txt`, `references/rfc5893.txt`, `references/rfc5894.txt` (the August 2010 text publications)
- `references/rfc3492.txt` (March 2003)
- `references/tr46-36.html` (`https://www.unicode.org/reports/tr46/tr46-36.html`)

The undated UTS #46 URL is not the pin. RFC HTML is not the pin: those pages mark headings with `span` elements the extractor does not read as sections. No corrigendum of these editions is pinned. RFC 5894 is informational and is not a leaf of this claim.

## How this ontology refers to others

The queue edge is `gufo-unicode-core`. That edge is not an `owl:imports`. The spine imports gUFO and markup only.

| Document | Cited edition | Ontology and modeled edition | Test and row |
|---|---|---|---|
| gUFO | gUFO 1.0.0 | `http://purl.org/nemo/gufo#` | Import. Not a reference-table choice. |
| markup | the middle ontology | `https://hiltonroscoe.com/ns/gufo/markup#` | Import. Publication, formal language, constraint, violation, amends, and alignsWith stay there. |
| RFC 5890–5894, RFC 3492, UTS #46 revision 36 | the pins above | this ontology | The subject. |
| UAX #15 | RFC 5890: Revision 31, September 2009. RFC 5891: September 2009 and an undated latest URL. RFC 5892: undated, with Unicode 5.2 code points | `https://hiltonroscoe.com/ns/gufo/uax15#` models revision 58, 2026-08-12, Unicode 18.0.0 | T2. Records in `ontology/references.ttl`. Not an import. No normalization-form class. |
| UAX #9 | September 2009 and an undated latest URL | `https://hiltonroscoe.com/ns/gufo/uax9#` models revision 52, 2026-09-01, Unicode 18.0.0 | T2. Record in `ontology/references.ttl`. Not an import. Bidi_Class membership is recorded. |
| Unicode 5.2.0 | the August 2010 repertoire | none | T4. Citation in the spine A-box. |
| Unicode 18.0.0 | the version of revision 36; the bibliography also says "latest" | `https://hiltonroscoe.com/ns/gufo/unicode#` has no ontology | T4. Not an import. "Latest" is not a dated match. |
| UAX #44 | undated character-database URL in UTS #46 | none | T4. Not an import. |
| RFC 1034, RFC 1035, RFC 1123 | November 1987, November 1987, October 1989 | none | T4. Not an import. |
| ANSI X3.4-1968 | the ASCII edition RFC 5890 names | none | T4. Not an import. |
| RFC 3490, RFC 3491, RFC 3454 | IDNA2003 and stringprep | none | T4. Not an import. IDNA2008 is not a subclass of an IDNA2003 class. |
| The mapping draft named by the August 2010 RFCs | not a catalog member | none | T4. Not axiomatized. |

UTS #46 processing is not a subclass of the IDNA2008 protocol. IDNA2008 validates a label as presented and does not map it first. UTS #46 maps code points before validation. The classes are disjoint. They are the same ontology, so the relation is not `markup:alignsWith`.

A U-label is not a subclass of an LDH label. Every LDH character is ASCII. A U-label contains at least one non-ASCII character. The classes are disjoint.

Lookup is not a subclass of registration. Registration applies registry restrictions and does not take an A-label as its input. Lookup accepts an A-label and does not apply those restrictions. The events are disjoint.

## Phases

| Phase | Module | Leaves |
|---|---|---|
| P1 | `ontology/foundational.ttl` | None. The spine declares no domain class. |
| P2 | `ontology/idna.ttl` | The leaves in `ontology/clauses.ttl`. Encoded terms are the label kinds, the closed category and status sets, the protocol events, and the constraints. Recorded leaves are character tables, contextual and bidi tests, registry restrictions, and the Punycode and UTS #46 walks. `rfc5890-4.2` is not-applicable because it is a numeric length limit. |

The leaf enumeration is `ontology/clauses.ttl`. Coverage is `ontology/coverage.ttl`. One entry per leaf. Predicates are the `cov` vocabulary at `https://hiltonroscoe.com/ns/gufo/coverage#`. Individuals stay in this namespace, and coverage local names use `Coverage-`.

Clause numbers are qualified by document (`rfc5890-2.3.1`, `uts46-4-2-toascii`) because the same section number occurs in more than one pin. UTS #46 numbers are the extractor's section ids from `references/tr46-36.html`.

## Leaf rules

- Encoded: `rfc5890-1.1`, `rfc5890-2.3.1`, `rfc5890-2.3.2.1` through `rfc5890-2.3.2.6`, `rfc5891-4`, `rfc5891-4.2.2`, `rfc5891-4.2.3.1`, `rfc5891-4.2.3.2`, `rfc5891-4.4`, `rfc5891-5`, `rfc5892-2`, `rfc5892-2.1` through `rfc5892-2.10`, `rfc5892-3`, `rfc3492-5`, `uts46-1-3-transition-considerations`, `uts46-2-unicode-idna-compatibility-processing`, `uts46-3-1-std3-rules`, `uts46-4-1-1-usestd3asciirules`, `uts46-4-2-toascii`, `uts46-4-3-tounicode`, `uts46-5-idna-mapping-table`.
- Recorded, with a rationale that names the character database, a neighborhood test, or a state-dependent deviation: `rfc5891-4.2.3.3`, `rfc5891-4.3`, `rfc5892-4`, `rfc5893-2`, `rfc3492-6.2`, `rfc3492-6.3`, `uts46-1-3-2-deviations`, `uts46-6-mapping-table-derivation`, `uts46-step-1-define-a-base-mapping` through `uts46-step-7-produce-the-final-status-and-mapping-values`, `uts46-9-idna-derived-property`.
- Not applicable: `rfc5890-4.2` (U-label lengths). The leaf sets `numericLimit true`.
- Other sections of the seven pins are not leaves of this claim. Hex rows the text extractor reads out of the RFC 5892 code-point table are not leaves. The version tokens `16-0` and `11-0` under UTS #46 migration are not leaves.
- `recorded` needs `nonAxiomatizationRationale`. The rationale names the missing character data or the procedure. It does not use a boilerplate sentence.
- Pin the editions in `references/` before adding a leaf. The gate re-extracts each HTML and text file there. `ontology/extracted-manifest.txt` is that extraction. `ontology/provisions.tsv` is the requirement rows.
- Competency questions live in `cq/`. A negative is `cq:form` `inconsistency` or `disjoint`. An expected count of 0 does not pass.

## Type / token

A label, a domain name, a derived value, a mapping status, and a processing mode are abstract individuals. The closed sets are enumerations. Particular: abstract individual. Stereotype: `gufo:AbstractIndividualType`.

Registration, lookup, Punycode conversion, ToASCII, and ToUnicode are events. Particular: event. Stereotype: `gufo:EventType`. A before-and-after step of Punycode or of the mapping-table derivation is not a further event class.

The publications are individuals of `markup:NormativePublication`. RFC 5890 and UTS #46 are in the host role. They are not a new publication kind. `markup:alignsWith` is not used inside this ontology.
