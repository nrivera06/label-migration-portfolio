# Industrial label migration

**Nicholas Rivera · AI Software Engineering Intern · Seagull Software**

Industrial labels need to remain editable and scan correctly when moved between platforms. During my internship, I built a migration engine to automate that work and flag conversions that needed review.

> This is a portfolio explanation based on my resume. It does not contain the company’s source code, templates, customer data, or production tools. The diagram below illustrates the workflow at a high level.

```mermaid
flowchart LR
    A[Legacy label] --> B[Convert objects]
    B --> C[Editable cloud template]
    C --> D[Check output]
    D --> E[Review findings]
```

## Why this was difficult

A label contains more than a picture: text placement, individual glyph widths, barcodes, and editable objects all matter. A barcode can look correct yet encode the wrong information. I used deterministic conversion and independent verification alongside an advisory AI analysis layer.

## My contributions

- Built a migration engine that reduced conversion from hours to seconds per label.
- Calibrated character metrics to within 0.4% of measured renders, and implemented barcode encoders validated by physical scans.
- Built checks that identified incomplete conversions rather than silently dropping objects.

## Evaluation reported on my resume

| Measure | Result |
| --- | --- |
| Evaluated objects | 1,180+ |
| Deterministic object coverage | 92% |
| Production labels / sizes | 44 / 21 |
| Silent drops in evaluation | 0 |

The original system depended on company infrastructure and is not included here.


## Interactive walkthrough

[Open the visual demo](https://nrivera06.github.io/label-migration-portfolio/demo.html) to try three fictional review scenarios in your browser. No installation or company account is needed.

To run locally, download this repository as a ZIP, extract it, and open `demo.html` in any modern browser. The demo uses fictional data, does not process real labels, and does not contain the original system.
