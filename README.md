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

## Event-B

Read with `skills/eventb-spec-reading/SKILL.md` against `references/tr50-35.html`. The procedure selects no machine. No Event-B context, abstract machine, refinement, or coverage registry is added. There is no `eventb/` directory and no Camille text. No Rodin save is committed. `ci/upstream.lock` and the callers of `gufo-ci` stay as they are on `main`.

The closure document is the module that declares the leaf's `cov:addressedBy` term. Imports are only `owl:imports`. `ontology/alignment.ttl` is `markup:alignsWith` and is not an import. `ontology/references.ttl` is a citation and is not an import. `*-abox.ttl` is skipped.

| Leaf term | Closure document | Imports | Does not import |
|---|---|---|---|
| `uts50:InformativeCharacterProperty`, `uts50:VerticalOrientationValue`, `uts50:CodeChartReference`, `uts50:DistinctGlyphValue` | `https://hiltonroscoe.com/ns/gufo/uts50#orientation` | the spine `https://hiltonroscoe.com/ns/gufo/uts50#`, and through it gUFO and markup | `https://hiltonroscoe.com/ns/gufo/uts50#scope`, `https://hiltonroscoe.com/ns/gufo/uts50#conformance` |
| `uts50:OrientationCluster`, `uts50:SquaredWord`, `uts50:RightToLeftLayout`, `uts50:FullwidthQuotationMark` | `https://hiltonroscoe.com/ns/gufo/uts50#scope` | the spine only | `https://hiltonroscoe.com/ns/gufo/uts50#orientation`. A vo value, a glyph kind, and the code-chart frame are not carriers |
| `uts50:HigherLevelOverride` | `https://hiltonroscoe.com/ns/gufo/uts50#conformance` | the spine only | `https://hiltonroscoe.com/ns/gufo/uts50#orientation` and `https://hiltonroscoe.com/ns/gufo/uts50#scope` |

`5-data-file` and `revision-35` have no `cov:addressedBy`, and no class carries either clause number. The sentence is recorded. The document IRIs are `https://hiltonroscoe.com/ns/gufo/uts50#`, `https://hiltonroscoe.com/ns/gufo/uts50#orientation`, `https://hiltonroscoe.com/ns/gufo/uts50#scope`, and `https://hiltonroscoe.com/ns/gufo/uts50#conformance`. The procedure does not pick the orientation module in order to reach the four values. `references` is addressed by `uts50:uax41`, which is typed only in `ontology/foundational-abox.ttl`. That file is skipped, and no reasoned module types the individual, so the leaf has no closure document.

No passage reaches Transition. A before/after whose value is a class this closure does not import is `recorded`. An edition that names no single after-state is `recorded`. A closed enumeration, a disjointness, or a functional link with no before and no after stays in the OWL module.

| Clause | Reading |
|---|---|
| 1, author choice | `event: none; carrier: https://hiltonroscoe.com/ns/gufo/uts50#VerticalOrientationValue; class: Undetermined; claim: unresolved.` Clause 1 lets an author set the orientation of one occurrence or of every occurrence. The choice can differ across documents, and a preferred orientation may change. The edition names no single after-state. |
| 1, default | `event: none; carrier: none; class: Not imported; claim: not-imported, no ontology IRI.` When the author has not specified an orientation, clause 1 says the orientation is the property, and that a renderer can use the property without the font tables. The value for a character is the assignment file named again in clauses 2 and 5. That file is a citation and has no ontology, so the produced value is not a carrier. Choosing nondeterministically among U, R, Tu, and Tr would drop the unambiguous assignment. Those four individuals stay the enumeration in the orientation module. |
| 2, override | `event: none; carrier: https://hiltonroscoe.com/ns/gufo/uts50#HigherLevelOverride; class: Undetermined; claim: unresolved.` Clause 2 says a higher-level protocol may override the default, through markup or a layout preference. The edition names no resulting orientation. |
| 2, property and data file | `event: none; carrier: none; class: Not imported; claim: not-imported https://hiltonroscoe.com/ns/gufo/uts50#orientation.` The informative property and the statement that a character is not confined to the property's orientation are about `uts50:InformativeCharacterProperty`. The conformance module does not import the orientation module. The Unicode Standard's definition of an informative property is the citation `uts50:unicodeStandard`, and that standard has no ontology here. |
| 3.1, four values | `event: none; carrier: https://hiltonroscoe.com/ns/gufo/uts50#VerticalOrientationValue; class: Classification; claim: enumeration https://hiltonroscoe.com/ns/gufo/uts50#VerticalOrientationValue.` Table 1 is the closed set U, R, Tu, and Tr. The OWL module keeps the enumeration. `event: none; carrier: https://hiltonroscoe.com/ns/gufo/uts50#VerticalOrientationValue; class: Classification; claim: functional https://hiltonroscoe.com/ns/gufo/uts50#comparedTo.` Every value is compared with the code-chart appearance. That link is part of the value. |
| 3.1, glyph and fallback | `event: none; carrier: https://hiltonroscoe.com/ns/gufo/uts50#VerticalOrientationValue; class: Classification; claim: functional https://hiltonroscoe.com/ns/gufo/uts50#usesGlyph.` U and R use the code-chart glyph. Tu and Tr use a distinct vertical glyph. `event: none; carrier: https://hiltonroscoe.com/ns/gufo/uts50#DistinctGlyphValue; class: Classification; claim: functional https://hiltonroscoe.com/ns/gufo/uts50#fallsBackTo.` The fallback for Tu is the upright chart glyph, and the fallback for Tr is the chart glyph rotated 90 degrees clockwise. Both links are part of the value. There is no event. `event: none; carrier: https://hiltonroscoe.com/ns/gufo/uts50#ChartGlyphValue; class: Classification; claim: disjoint https://hiltonroscoe.com/ns/gufo/uts50#DistinctGlyphValue.` |
| 3.2.1, cluster definition | `event: none; carrier: https://hiltonroscoe.com/ns/gufo/uts50#ClusterDefinition; class: Undetermined; claim: unresolved.` Clause 3.2.1 offers the legacy grapheme cluster and the extended grapheme cluster and does not choose one. `markup:alignsWith` does not import `https://hiltonroscoe.com/ns/gufo/uax29#`. |
| 3.2.1, cluster orientation | `event: none; carrier: none; class: Not imported; claim: not-imported https://hiltonroscoe.com/ns/gufo/uts50#orientation.` The clause says one orientation applies to the whole cluster: an enclosing combining mark yields U, and otherwise the cluster takes the first character's value. U and the other vo values are declared in the orientation module, which the scope module does not import. |
| 3.2.2, squared word | `event: none; carrier: none; class: Not imported; claim: not-imported https://hiltonroscoe.com/ns/gufo/uts50#orientation.` Clause 3.2.2 identifies the squared compatibility characters by Tu and says the horizontal and vertical arrangements differ. Tu and the glyph kinds are declared in the orientation module, which scope does not import. |
| 3.2.2, components | `event: none; carrier: https://hiltonroscoe.com/ns/gufo/uts50#SquaredWord; class: Undetermined; claim: unresolved.` The clause says the component characters are assigned U, Tu, or Tr and does not choose one value. |
| 3.2.3 | `event: none; carrier: https://hiltonroscoe.com/ns/gufo/uts50#RightToLeftLayout; class: Undetermined; claim: unresolved.` Clause 3.2.3 says the handling of right-to-left scripts is not specified. The edition names no orientation. |
| 3.2.4, four marks | `event: none; carrier: https://hiltonroscoe.com/ns/gufo/uts50#FullwidthQuotationMark; class: Classification; claim: enumeration https://hiltonroscoe.com/ns/gufo/uts50#FullwidthQuotationMark.` The clause names four quotation marks. The OWL module keeps that enumeration. |
| 3.2.4, vertical glyph | `event: none; carrier: https://hiltonroscoe.com/ns/gufo/uts50#FullwidthQuotationMark; class: Undetermined; claim: unresolved.` The font's vertical-alternates table and the layout software choose whether a fullwidth glyph is rotated or replaced. The edition names no single glyph. |
| 3.2.4, other vertical forms | `event: none; carrier: none; class: Not imported; claim: not-imported https://hiltonroscoe.com/ns/gufo/uts50#orientation.` The note identifies those vertical forms with the vertical forms of other characters. The glyph kinds are declared in the orientation module, which scope does not import. |
| 3.3, reference frame | `event: none; carrier: https://hiltonroscoe.com/ns/gufo/uts50#CodeChartReference; class: Classification; claim: enumeration https://hiltonroscoe.com/ns/gufo/uts50#CodeChartReference.` Clause 3.3 makes the code-chart appearance the frame the property is compared with. The OWL module keeps that frame. |
| 3.3, rendering | `event: none; carrier: https://hiltonroscoe.com/ns/gufo/uts50#CodeChartReference; class: Undetermined; claim: unresolved.` A rendering system may store a different orientation than the charts, and a higher-level protocol may combine font tables with the property. The edition names no single calculated orientation. |
| 4, illustration | `event: none; carrier: https://hiltonroscoe.com/ns/gufo/uts50#GlyphIllustration; class: Classification; claim: disjoint https://hiltonroscoe.com/ns/gufo/uts50#FontSupportRequirement.` Table 3 is exemplary. Showing a glyph there does not require a font to supply it. The illustration and a font-support requirement are disjoint. |
| 4, font glyph | `event: none; carrier: https://hiltonroscoe.com/ns/gufo/uts50#DistinctGlyphValue; class: Undetermined; claim: unresolved.` The clause leaves the vertical glyph, and a regional horizontal glyph, to the font developer. The edition names no single glyph. |
| 5 | Recorded against the four document IRIs above. The data file is the code-point assignment. The procedure stops before a carrier is accepted. The file has no ontology. |
| references | Recorded. No closure document. The references section points at UAX #41 and adds no enabling condition and no after-state. That annex is not imported. |
| revision 35 | Recorded against the four document IRIs above. The revision names assignment changes in the data file. The procedure stops before a carrier is accepted. |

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
