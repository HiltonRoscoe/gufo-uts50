# gUFO-Unicode Vertical Text Layout

A gUFO specification ontology. Namespace `https://hiltonroscoe.com/ns/gufo/uts50#`. Turtle prefix `uts50`.

The ontology is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The pinned edition in `references/` stays under the publisher's terms.

The gate is `com.hiltonroscoe.gufo:gufo-harness`. This repository does not vendor gUFO or the gUFO shapes. `Bundled.gufoOntology()` and `Bundled.gufoShapes()` supply them. Manifest and registry terms are `https://hiltonroscoe.com/ns/gufo/coverage#`, prefix `cov`, from `com.hiltonroscoe.gufo:gufo-coverage`. Clause and coverage individuals stay in this namespace. The spine declares `cov:clauseNumber` and does not import the vocabulary.

## Edition

Unicode Standard Annex #50, Unicode Vertical Text Layout, revision 35, dated 2026-07-31, Unicode 18.0.0. The pin is `references/tr50-35.html` (`https://www.unicode.org/reports/tr50/tr50-35.html`). The undated latest URL is not the pin. Revision 33 is not the pin. No corrigendum of revision 35 is pinned.

The pinned text calls the document a Unicode Standard Annex. It defines the informative Vertical_Orientation property. It does not define a formal language.

`formalize-everything` records one normative reference from `https://www.unicode.org/reports/tr50/` to `https://www.unicode.org/reports/tr41/`, with the annex identified as UAX #50 and issued 2026-07-31. The pin resolves that bibliography to UAX #41 revision 38. The reference rows are in `docs/clause-map.md`.

The gate re-extracts `references/tr50-35.html` and compares it with `ontology/extracted-manifest.txt` and `ontology/provisions.tsv`. The provisions table is empty: the pin has no uppercase RFC 2119 keywords.

## Gate

```powershell
.\ci\gate.ps1
```

The gate is the OWL 2 DL profile, HermiT consistency and coherence, gUFO SHACL, the competency catalog, and a coverage entry for every leaf. A negative is an inconsistency probe or an asserted `owl:disjointWith`. The sibling checkout `../gufo-markup` supplies the markup import. `ci/upstream.lock` names `main` for coverage, harness, and markup.

Definitions in the Turtle are original wording. `uts50:specQuote` is declared and unused.

When the gate fails, use `skills/ontology-inconsistency-triage/`. Fix a modeling error. Stop when the specification text does not force the reading.

## Layout

```
references/tr50-35.html          pinned revision 35
ontology/foundational.ttl        spine. Imports gUFO and markup. No domain class
ontology/orientation.ttl         vo values, code-chart frame, glyph kinds
ontology/scope.ttl               cluster, squared word, right-to-left, quotation marks
ontology/conformance.ttl         informative property and higher-level override
ontology/alignment.ttl           alignsWith the grapheme-cluster variant
ontology/references.ttl          UAX #29 citation record. Not reasoned
ontology/clauses.ttl             leaf manifest
ontology/coverage.ttl            one entry per leaf
docs/clause-map.md               clause to phase map and reference rows
```

Upstreams are the default-branch tips named in `ci/upstream.lock`. Callers of `gufo-ci` use `@main`.
