# Scoring Explained

Every submission is inspected live and scored out of 100.

| Component | Weight | What earns it |
| --- | ---: | --- |
| Website accessibility | 20 | Site reachable, DNS + HTTPS healthy |
| Security / HTTPS | 15 | HTTPS base, plus security headers — meta-tag policies count, so GitHub Pages sites aren't docked for headers they can't set |
| Content quality | 20 | Visible prose depth **or** interactive depth (buttons, inputs, canvas, video) — deep apps aren't scored like empty pages; prose still earns the only perfect mark |
| Documentation | 15 | Docs/README length, 200+ words for full credit |
| Functionality | 15 | Renders cleanly, no console errors, mobile viewport, no broken images/links |
| Metadata completeness | 10 | Required fields plus documentation, repository, pricing, contact |
| Trust consistency | 5 | Claims match what inspection finds |

## Caps and bands

- No documentation **and** no repository: capped at **69**.
- Also no contact: capped at **59** (reject).
- **85+** auto-approve · **70–84** manual review · **60–69** corrections requested · **<60** reject.

## Calibration notes

- A thin demo page with no docs, no repo, and no contact scored 59 and was rejected — that's the floor working as intended.
- A real app with deep docs but little on-page prose scored 92.4 after interactive-content credit was added.
- Scores are a technical quality signal, not a guarantee a service is trustworthy.
