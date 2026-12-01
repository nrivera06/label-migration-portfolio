# Industrial label migration: engineering for precision

**Nicholas Rivera · AI Software Engineering Intern, Seagull Software · Summer 2026**

Industrial labels are small, but the requirements are unforgiving. Migrating them requires preserving editable objects, layout, variable data, and barcode contents. A label that looks right can still carry the wrong information.

I built a migration engine that converted legacy templates into editable cloud templates, with object-level reporting and independent checks. This case study explains selected engineering decisions behind the original implementation.

> This is a source-informed technical overview. It omits company code, customer labels, datasets, credentials, and internal interfaces. Diagrams and examples are explanatory.

## Results at a glance

| Measure | Result reported on my resume |
| --- | --- |
| Migration time | Hours to seconds per label |
| Evaluated objects | 1,180+ |
| Deterministic object-level coverage | 92% |
| Label evaluation | 44 production labels, 21 sizes |
| Silent drops | Zero in the evaluated set |

These figures describe the evaluated set, not every possible label or end-to-end production accuracy.

## The problem

A label can contain fixed text, variable fields, images, shapes, and barcodes, each with its own geometry and behavior. Source and target systems can differ in anchors, text-box sizing, fonts, and barcode representation. The objective was to translate both appearance and meaning into an editable target, while making unsupported or uncertain cases visible.

## Conversion architecture

```mermaid
flowchart TB
 A[Source template and variables] --> B[Extract objects and geometry]
 B --> C[Apply conversion rules]
 C --> D[Build editable template]
 C --> E[Object report]
 D --> F[Independent barcode checks]
 E --> G[Visual and physical QA]
 F --> G
```

The core path parses structured source information, constructs corresponding target objects, and records what happened to each object. A separate verifier checks certain generated barcode values. The report directs reviewers to uncertain or incomplete conversions.

## Object conversion

| Object concern | Engineering question | Why it matters |
| --- | --- | --- |
| Text | Which content, font, size, and alignment should be represented? | A clipped or shifted field changes what a person reads. |
| Barcode | Which symbology and data should be encoded? | A plausible-looking symbol can carry the wrong data. |
| Images | How is an asset carried or referenced? | A reference may require an asset in the target environment. |
| Variables | Is a value fixed, supplied at runtime, or derived? | A sample value must not be mistaken for a live binding. |
| Unsupported objects | Can the target represent the feature faithfully? | An explicit finding is better than an unnoticed omission. |

The source can separate layout from runtime values. When a value or mapping is unavailable, the system records that uncertainty instead of treating the output as complete.

## Reconstructing text layout

A point-anchored source can require an explicit text box in the target. A fixed width per character is unreliable: an I and a W occupy different space, and an undersized box can clip text.

The implementation estimates rendered width using measured glyph advances when available, scales by font size, and constructs text bounds. If the source provides a paragraph box, that geometry can be used directly. Anchor adjustments account for centered and right-aligned text.

```mermaid
flowchart LR
 A[Text and font] --> B[Estimate glyph advances]
 B --> C[Calculate extent]
 C --> D[Adjust anchor]
 D --> E[Target text box]
```

My resume reports individual glyph calibration within 0.4% of measured renders. That is not a claim that every output layout is accurate within 0.4%; font substitutions and estimates still require visual review.

## Barcode correctness

A barcode must preserve the intended data and structure, not just its appearance. A physical scan during development exposed a generated barcode whose encoded fields were wrong, even though the object had been generated. That showed why a coverage count alone was insufficient.

The original implementation includes an independently written verification path that parses generated barcode values and checks their structure. Where expected fields are available, it compares the parsed output against them. Keeping verification separate from encoding helps reduce the risk that a shared mistake passes its own check.

```mermaid
flowchart LR
 A[Source fields] --> B[Encode value]
 B --> C[Independent parser]
 A --> D[Compare fields]
 C --> D
 D --> E[Pass or flag]
```

For example, if a label should encode a product identifier and a lot, the verifier can check whether the output parses into the intended fields. This establishes a data check; it does not prove a printed barcode will scan.

## Review: the worst finding sets the verdict

A high average can conceal a critical failure. The converter summarizes the most serious finding rather than allowing a coverage percentage to override a missing or questionable object.

| Outcome | Meaning |
| --- | --- |
| **Incomplete** | At least one object could not be converted. |
| **Needs review** | An identified finding requires attention. |
| **Ready for visual QA** | No outstanding conversion-side issue was identified; visual and print/scan QA still remain. |

Object accounting, data verification, visual review, and physical scan tests answer different questions. Passing one does not establish the others.

## Where AI fit

The project also included an advisory research path for unfamiliar mappings. It retrieves potentially relevant evidence, packages it with the source-object context, and uses a hosted model to propose mappings or flag uncertainty. Proposals require evidence citations and are subject to engineering review.

```mermaid
flowchart LR
 A[Source object] --> B[Retrieve evidence]
 B --> C[AI proposal]
 C --> D[Engineering review]
 D --> E[Approved rule if justified]
```

Similarity helps find potentially relevant evidence; it does not prove that a mapping is correct. AI proposals do not independently approve mapping rules or generate the final template. The deterministic converter and advisory path are distinct components with different maturity.

## What I learned

I entered the internship thinking that improving the AI model was the key to improving an AI system. This project changed how I approached the problem. Where the output had to be exact, deterministic logic enforced conversion and validation; AI helped investigate uncertain mappings. Real-world testing, including physical scans, remained essential.

---

*This case study describes selected work at a high level. Original project code and proprietary artifacts are not included.*
