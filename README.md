# Sipeng Chen — personal website

A static academic website with a deep navy background (#102a6b), white text, and warm gold contact icons (#cca273). Text is enlarged throughout. No installation or build is required.

## Files

- `dist/index.html`: About, News, Selected Publications.
- `dist/personal.html`: personal introduction.
- `dist/styles.css`: responsive styles, keyboard focus, reduced motion, print styles.
- `dist/assets/kitty_explains_to_sipeng.png`: favicon preserved from the original website; the About portrait has been removed.

## Use with GitHub Pages

The downloadable ZIP places the website files directly at its root. Upload `index.html`, `personal.html`, `styles.css`, and the `assets` folder to the root of `Sippengg/Sippengg.github.io` on the branch already used for GitHub Pages, replacing files with the same names. Preserve other repository files. Existing `script.js` is no longer referenced and can remain.

The current GitHub Pages website has not been modified by this workflow.

## Content decisions and evidence (checked October 2, 2026)

News uses months rather than claiming individual email receipt dates.

| News | Displayed date | Basis |
| --- | --- | --- |
| Invited reviewer, ICLR 2027 | September 2026 | User-confirmed role; invitation was discussed in September. |
| OptiINR, ECCV 2026 | June 2026 | User-confirmed acceptance; coauthor news dates it June 20, 2026: https://anthonyzhang.me/ and https://anthonyzhang.me/site-data.js |
| Compound Flooding, KDD 2026 | May 2026 | Accepted status at https://arxiv.org/abs/2506.04281 ; official AI for Sciences notification schedule is May 16, 2026: https://kdd2026.kdd.org/ai4sciences-track-call-for-papers/ . Month is inferred from this schedule, not from a personal notification email. |
| RAMBO, ICML 2026 | April 2026 | Published proceedings: https://proceedings.mlr.press/v306/zhang26dn.html ; coauthor news dates acceptance April 30, 2026: https://anthonyzhang.me/ and https://anthonyzhang.me/site-data.js |
| Adaptive Dice Loss, ICLR 2025 workshop | March 2025 | Paper: https://www.climatechange.ai/papers/iclr2025/60 ; official decision schedule is March 5, 2025: https://www.climatechange.ai/events/iclr2025 . Month is inferred from this schedule. |

### Publication versions

- `SF²Bench` (the original list says SFBench) is the v1 title of arXiv:2506.04281, now titled `Uncovering Insights of Compound Flooding with Data-Driven AI`. The accepted paper is listed once, with the earlier title linked beneath it. The repeated Compound Flooding entry was removed. Sources: https://arxiv.org/abs/2506.04281v1 and https://arxiv.org/abs/2506.04281 . ACM publication: https://doi.org/10.1145/3770855.3818951 .
- OptiINR uses the user-confirmed ECCV title. arXiv:2509.23139 still displays its earlier title `Beyond Heuristics: Globally Optimal Configuration of Implicit Neural Representations`. Source: https://arxiv.org/abs/2509.23139 . Code: https://github.com/Sippengg/OptiINR .
- `LM²otifs` is shown under its requested original title, linking v1. Its July 2026 revision is called `Towards Structurally Explainable Machine-Generated Text Detection: A Graph-Perspective Framework` and is linked separately. The listed authors correspond to v1. The user confirmed it is a preprint, so no acceptance news was added. Sources: https://arxiv.org/abs/2505.12507v1 and https://arxiv.org/abs/2505.12507 .
- `Refresh or Realize?` is a September 2026 preprint: https://arxiv.org/abs/2609.32298 .
- `Multi-Fidelity Flow Matching` is a May 2026 preprint: https://arxiv.org/abs/2605.16118 . Its second author is Junliang Liu, not Jason Liu.

All four confirmed accepted works appear in News. Other listed works are preprints. No CORE rankings or acceptance statuses were inferred from submission alone.

Personal copy follows the user's provided facts and chosen lighthearted tone.

## Update (November 27, 2026)

- **EACL 2027 Findings.** The machine-generated text detection paper (arXiv:2505.12507) was accepted to the Findings of EACL 2027; the user reports the acceptance as November 17, 2026, shown in News as Nov 2026. It is now listed under the user-provided accepted title `Towards Structurally Graph-Based Explainable Machine-Generated Text Detection`, with the original `LM²otifs` title linked beneath it as the earlier version (same pattern as the KDD entry). arXiv v2 (July 2026) still displays `Towards Structurally Explainable Machine-Generated Text Detection: A Graph-Perspective Framework`. The author list follows arXiv v2, which adds Mo Sha relative to v1. Conference: https://2027.eacl.org/ .
- **Learning the Missing Derivative** is a November 2026 preprint: https://arxiv.org/abs/2611.16650 .
- **Singular-Support Fields** is a November 2026 preprint whose arXiv submission is still pending. The PDF is hosted in this repository at `assets/papers/singular-support-fields.pdf`, and the title and PDF links point there. **To do once arXiv announces it:** replace both links in `index.html` (marked with a `TODO` comment) with the arXiv `abs` and `pdf` URLs; the hosted PDF can then be removed.
- Publications stay in reverse chronological order. Preprints are not announced in News, as before.
