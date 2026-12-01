# t3-lectern Design Baseline

This document locks the finalized visual design and distilled interaction scope for **t3-lectern** (`For T3 Code`), captured in [`design/prototype/lectern-console.html`](../design/prototype/lectern-console.html).

## Architecture Principles

1. **Single-Thread Study Workbench**: One learning direction lives inside one T3 Code thread. The permanent side-browser console stays bound to that direction and drives structured actions (`开始测验`, `发起费曼补漏`, advancing to the next step) while keeping chat context clean when switching into isolated Feynman drills or the next lesson.
2. **Ruthless Scope Discipline**: Keep only what directly serves the learning loop. Chat history, transcript slices, and ad-hoc review belong in the T3 Code thread scrollback itself — not duplicated in the console.

## Visual & Hardware Language (Braun / Mechanical Console)

- **Warm Anodized Aluminum Chassis**: Brushed warm aluminum (`#EFEBE4` → `#DFD9D0`) with riveted panel seams and recessed paper-on-paper content well.
- **Unambiguous Top Split-Flap Deck**:
  - Classic matte-charcoal mechanical split-flap (`0 3`) showing the current step number; flips smoothly on step transitions (`0 3 → 0 4`).
  - Single clear two-line title hierarchy beside the flap: muted eyebrow (`第 2/5 级 · 数据库与事务` + `3/7 步`) over bold primary lesson title (`事务隔离级别`). No duplicate title below the bezel.
- **Vernier Phase Drum**: Recessed track with ruler ticks and vermilion knurled carriage gliding across `01 上课` · `02 测验` · `03 补漏`.
- **Unified Dual-Key Machined Bezel**: Matte-carbon primary action key (`开始测验` / `发起费曼补漏` / `开始第 N 步`) paired side-by-side with a warm-titanium secondary key (`稍后测` / `先下一步` / `暂存`) inside the same recessed bezel, plus a single-line context hint beneath.
- **Progress List (`进度`)**:
  - Segmented `课 · 测 · 补` indicator tray using calm solid emerald (`#299E62`) for completed stages and vermilion (`#D84B28`) for the active stage.
  - Current step rendered as a cleanly elevated warm-ivory plaque (slightly taller than inactive rows, zero left colored stripe).
- **3-Key CNC Cassette Bank**: Bottom warm-graphite cavity holding three mechanical piano keys (`进度` / `漏洞` / `档案`) with physical depression, centered micro-LED bar, and seamless paper-on-paper horizontal card slide.
- **Archive (`档案`)**: Distilled 2-tab layout (`文件` + `阶梯`) housing generated learning artifacts and the global multi-level roadmap.
