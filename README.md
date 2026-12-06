# Lean Blueprint and Monographs (English & Chinese) for RH and GRH

**English** · [简体中文](README.zh.md)

> Featured on [riemannhypothesissolved.com](https://riemannhypothesissolved.com/) — an interactive map and resource hub for the Lean 4 proof of the Riemann hypothesis.

## Lean blueprint

This Chinese-language blueprint is based on the readable edition of [lsernau/grh-lean](https://github.com/lsernau/grh-lean), a Lean formalization of the generalized Riemann hypothesis for Dirichlet L-functions. Its five chapters cover the geometric data and weighted prime remainders, the proofs of Theorems A, B, and C and the main inequality, and the deductions leading to the five public theorems. The HTML edition includes an interactive dependency graph with links to the statements, proofs, and corresponding Lean declarations.

- [Preview the PDF on GitHub](blueprint.pdf) · [Download the PDF](https://github.com/Euler2023/grh-blueprint/releases/latest/download/blueprint.pdf)
- [Download the HTML bundle](https://github.com/Euler2023/grh-blueprint/releases/latest/download/grh-blueprint-html.zip)
- [Browse releases](https://github.com/Euler2023/grh-blueprint/releases)

## Monographs (Chinese and English)

*From Theta Lifts to the Proof of the Generalized Riemann Hypothesis* builds on the blueprint and develops the argument from theta lifts and the main inequality to the Riemann hypothesis and the generalized Riemann hypothesis for Dirichlet L-functions. Links in the text point to specific lines in a pinned revision of the upstream Lean source. Both English and Chinese editions are included, and the English monograph is also available for download on [Hexagon](https://hexagonmath.org/2611.01479v1) (`https://hexagonmath.org/2611.01479v1`).

<p align="center">
  <a href="monograph/GRH_Monograph_EN.pdf" title="Open the English monograph PDF">
    <img src="monograph/figures/cover-illustration.png" width="420" alt="Shared monograph cover illustration showing theta lifts, the critical line, and the proof roadmap">
  </a>
  <a href="monograph/figures/proof-dependencies-en.pdf" title="Open the vector proof dependency map">
    <img src="monograph/figures/proof-dependencies-en.png" width="236" alt="English proof dependency map">
  </a>
</p>

- [Download the English monograph on Hexagon (`2611.01479v1`)](https://hexagonmath.org/2611.01479v1)
- [Preview the English monograph PDF on GitHub](monograph/GRH_Monograph_EN.pdf)
- [Preview the Chinese monograph PDF on GitHub](monograph/GRH_Monograph.pdf)
- [Download the English Hexagon source bundle (ZIP)](monograph/GRH_Monograph_EN_hexagon.zip)
- [LaTeX source and build instructions](monograph/README.md)

## Updates

- **2026-12-06**: Noted that this project is featured on [riemannhypothesissolved.com](https://riemannhypothesissolved.com/) in `README.md`, `README.zh.md`, and `monograph/README.md`.
- **2026-12-01**: Added the Hexagon release and download link ([https://hexagonmath.org/2611.01479v1](https://hexagonmath.org/2611.01479v1)) to `README.md`, `README.zh.md`, `monograph/README.md`, and both the English and Chinese monograph abstracts; rebuilt both monograph PDFs and updated `monograph/GRH_Monograph_EN_hexagon.zip`.
- **2026-11-30**: Switched the primary repository README to English (`README.md`, with the Chinese edition moved to `README.zh.md`) and updated the GitHub About description to English. Rewrote the English and Chinese monograph abstracts detailing the `lsernau/grh-lean` source, the Codex/Gemini drafting and verification workflow, the 24-squares-to-theta-lifts background draft, and sharing on Hexagon (`hexagonmath.org`); rebuilt both PDFs and added the pure-`.tex` self-contained English submission archive `monograph/GRH_Monograph_EN_hexagon.zip` (inlined bibliography, portable `pdfLaTeX`/`XeLaTeX`/`LuaLaTeX`).
- **2026-11-27**: Added the full English monograph edition (`monograph/GRH_Monograph_EN.pdf` and `monograph/en/`), updated the Chinese monograph edition and bilingual titles, and introduced a redesigned shared vector TikZ cover illustration featuring a 50-digit Hardy $Z(t)$ curve, the first six nontrivial zeros, and a clickable proof roadmap.

## Read the HTML edition locally

Extract the ZIP archive, enter the `grh-blueprint-html` directory, and run the following command. Then open the [blueprint home page](http://127.0.0.1:8765/) in your browser.

```bash
python3 -m http.server 8765 --bind 127.0.0.1
```

The bundle includes the MathJax and Graphviz assets for offline reading. Following links to Lean source files requires an internet connection. To follow links from the PDF, download it and open it in a local PDF viewer.

## Sources and attribution

The blueprint follows Anthropic's readable rewrite of Levent Alpöge's Lean proof. Its source links point to specific lines in pinned upstream commits. [Readable Lean formalization](https://github.com/lsernau/grh-lean/tree/72fead102f663d5c7a407964a13dc0cf9d977207/grh) · [Pinned Mathlib revision](https://github.com/leanprover-community/mathlib4/tree/56a005855ea17e0b0958f73ec801ae140b0a1679)

See the upstream [LICENSE](LICENSE), [NOTICE](NOTICE), and [ATTRIBUTION.md](ATTRIBUTION.md).
