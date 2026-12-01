# t3-lectern

A Braun-inspired mechanical study console and single-thread learning workbench for **T3 Code**.

## Core Idea

- **1 Learning Direction = 1 T3 Thread**: Learning happens continuously inside a single T3 Code thread, paired with a persistent side-browser study console (`localhost:4190/d/<direction>`).
- **Focused Learning Loop**: `上课` (Teach) → `测验` (Quiz) → `补漏` (Feynman Gap-Fix) → advance step.
- **Minimal Essential Surface**: Only three core console views behind a tactile 3-key cassette bank:
  - **进度**: Current level steps with segmented `课 · 测 · 补` indicators and quick note preview.
  - **漏洞**: Open knowledge gaps with root-cause evidence, one-click Feynman gap-fix, and collapsible closed-gap takeaways.
  - **档案**: Two clean tabs — `文件` (interactive diagrams, cheatsheets, labs, notes) and `阶梯` (multi-level learning roadmap & pass criteria).

## Design Baseline

- Interactive visual prototype: [`design/prototype/lectern-console.html`](design/prototype/lectern-console.html)
- Visual & interaction contract: [`docs/design-baseline.md`](docs/design-baseline.md)
