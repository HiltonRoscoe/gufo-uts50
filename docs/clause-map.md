# Clause-to-phase map

Unicode Standard Annex #50, Unicode Vertical Text Layout, revision 35, dated 2026-07-31, Unicode 18.0.0.

Pinned edition: `references/tr50-35.html`. The undated latest URL is not the pin. Revision 33 is not the pin. No corrigendum of revision 35 is pinned.

The pinned text calls this document a Unicode Standard Annex. It defines an informative character property and no formal language, so `uts50:annex50` is `markup:NormativePublication` and not `markup:HostSpecification`.

`formalize-everything` records the normative edge from `https://www.unicode.org/reports/tr50/` (identifier UAX #50, issued 2026-07-31) to the undated `https://www.unicode.org/reports/tr41/`. The pin's references section resolves that annex to `https://www.unicode.org/reports/tr41/tr41-38.html`.

## How this ontology refers to others

The spine comment repeats these rows. The first matching test is the row.

| Document | Cited edition | Ontology and modeled edition | Row |
|---|---|---|---|
| gUFO | | `http://purl.org/nemo/gufo#` | Import. Not a reference-table choice |
| markup | | `https://hiltonroscoe.com/ns/gufo/markup#` | Import. Publication, formal language, constraint, violation, amends, and alignsWith stay there |
| This annex | Revision 35, 2026-07-31, Unicode 18.0.0 | This ontology | The pin |
| UAX #41 | Revision 38, 2026-10-01, Unicode 18.0.0, `tr41-38.html`. The control plane names the undated `tr41/` URL | `https://hiltonroscoe.com/ns/gufo/uax41#` models that same revision, date, and Unicode version | T4. Same edition. No catalog-key construct. `uts50:uax41` is `markup:ReferencedPublication`. Not an import |
| The Unicode Standard | UAX #41 revision 38 names a latest locator and Version 18.0, `https://www.unicode.org/versions/Unicode18.0/` | `gufo-unicode-core` has no ontology | T4. Not an import. No character class |
| Unicode Character Database and UAX #44 | The database at `https://www.unicode.org/ucd/`, and UAX #44 with a latest locator and Version 18.0, `tr44-38.html` | `gufo-uax44` has no ontology | T4. Not an import. No character class |
| Data50 | A latest locator and Version 18.0, `https://www.unicode.org/Public/18.0.0/ucd/VerticalOrientation.txt` | None | T4. Not an import. The code-point map is not declared here |
| UAX #29 | UAX #41 revision 38 names a latest locator and Version 18.0, `https://www.unicode.org/reports/tr29/tr29-49.html` | `https://hiltonroscoe.com/ns/gufo/uax29#` models revision 49, 2026-09-01, Unicode 18.0.0 | T2. The cited entry is not that one dated edition. `ontology/references.ttl`. The spine does not import that ontology or `https://hiltonroscoe.com/ns/gufo/citation#` |

T1 matches nothing. Grove, XDM, the function library, and serialization are not this annex.

UAX #29, before the orientation-cluster axiom: this owner axiom is false: the extended grapheme cluster is the default mechanism and the legacy grapheme cluster is only a declared profile. This annex allows either and does not rank one as the default orientation unit. `uts50:OrientationCluster` is not a subclass of `https://hiltonroscoe.com/ns/gufo/uax29#GraphemeClusterVariant`. `ontology/alignment.ttl` states `markup:alignsWith`. That module does not import UAX #29.

## Phases

| Phase | Module | Leaves |
|---|---|---|
| P1 | `ontology/foundational.ttl` | `references`. No domain class |
| P2 | `ontology/orientation.ttl` | Overview, property values, code charts, glyph changes |
| P3 | `ontology/scope.ttl` | Grapheme clusters, squared words, right-to-left scripts, quotation marks |
| P4 | `ontology/conformance.ttl` | Conformance, data file, revision 35 |

Summary, Status, Contents, the title headings, and Acknowledgments are not leaves. Section 3 and section 3.2 have no opening text, so they are parents and not leaves. The extractor's id for section 3.2 is `values`, because the preceding property-value table uses that id and the heading anchor is `property_scope`.

## Leaves

| Clause id | Heading | Status |
|---|---|---|
| `1-overview-and-scope` | 1 Overview and Scope | encoded by `uts50:InformativeCharacterProperty` |
| `2-conformance` | 2 Conformance | encoded by `uts50:HigherLevelOverride` |
| `3-1-property-values` | 3.1 Property Values | encoded by `uts50:VerticalOrientationValue` |
| `3-2-1-grapheme-clusters` | 3.2.1 Grapheme Clusters | encoded by `uts50:OrientationCluster` |
| `3-2-2-squared-katakana-and-ideographic-words` | 3.2.2 Squared Katakana and Ideographic Words | encoded by `uts50:SquaredWord` |
| `3-2-3-right-to-left-scripts` | 3.2.3 Right-to-Left Scripts | encoded by `uts50:RightToLeftLayout` |
| `3-2-4-quotation-marks` | 3.2.4 Quotation Marks | encoded by `uts50:FullwidthQuotationMark` |
| `3-3-vertical-glyphs-in-the-code-charts` | 3.3 Vertical Glyphs in the Code Charts | encoded by `uts50:CodeChartReference` |
| `4-glyphs-changes-for-vertical-orientation` | 4 Glyphs Changes for Vertical Orientation | encoded by `uts50:DistinctGlyphValue` |
| `5-data-file` | 5 Data File | recorded. The Unicode 18.0.0 assignment file is a map OWL 2 DL cannot state |
| `references` | References | encoded by `uts50:uax41` |
| `revision-35` | Revision 35 | recorded. A change log of assignment edits, not a property rule |

## Type / token

A vo value is an abstract individual. Stereotype `gufo:AbstractIndividualType`. The class is equivalent to the enumeration of U, R, Tu, and Tr.

U and R use the code-chart glyph. Tu and Tr require a distinct vertical glyph. Tu falls back to U and is not U. Tr falls back to R and is not R. Every value is compared with the code-chart appearance.

An orientation cluster permits both the legacy and the extended cluster definition. A cluster with an enclosing combining mark takes U. Any other cluster takes the first character's value. Those two kinds are disjoint.

A squared word is identified by Tu and is not a vo value. A right-to-left vertical layout is not a vo value. Each of the four fullwidth quotation marks takes its vertical glyph from the font.

A higher-level override is not a `markup:Violation`. The property is not an exclusive-use constraint.

The illustrative glyph table is not a font-support requirement.
