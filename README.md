# Design Skills for Solo Founders

Design skills that stop your AI-built interfaces from looking like AI built them.

Synthesized from 8 expert UI/UX sources (4.3M+ combined views), industry guidelines (Apple HIG, Google Material Design, Vercel Web Interface Guidelines), and hundreds of hours of production design work. Every rule is evidence-backed with specific numbers, not vague guidance.

Built for solo founders who ship their own product UI with AI coding agents.

## Quickstart

```bash
npx skills@latest add nulight-design/skills
```

Pick the skills you want and which coding agents to install them on.

## The Problem These Skills Solve

### "My AI-generated UI looks generic"

Every AI coding agent produces the same output: Inter font, purple-on-white gradient, evenly distributed colors, emoji icons, redundant KPI cards. Users see it and immediately think "template."

**The fix:** [`/ui-baseline`](./skills/design/ui-baseline/SKILL.md) gives your agent specific design values (not vague principles) that separate professional from amateur. Tighten header letter-spacing to -2%. Use the 60-30-10 color ratio. Match icon size to font line-height. These are the numbers that design teams use internally but rarely publish.

### "I keep making the same design mistakes"

You ship a UI and something feels off, but you can't name it. The shadows are harsh. The spacing is random. The icons are mismatched. The button says "Submit." Each mistake is small, but they compound into an interface that erodes trust.

**The fix:** [`/anti-patterns`](./skills/design/anti-patterns/SKILL.md) is 84 "never do" rules organized as a 9-gate mental decision flow. Walk through it at every design stage. Each gate catches a category of mistakes before they compound downstream. Gate 1 catches planning failures. Gate 5 catches effect overuse. Gate 9 catches AI slop.

### "I don't know when my design is ready to ship"

You've built the UI. It looks okay. But is it actually ready? Are the button states all there? Does it work with long text? Did you test the empty state? You need a checklist, not a gut feeling.

**The fix:** [`/design-review`](./skills/design/design-review/SKILL.md) runs three phase-specific checklists against your UI: pre-design (did you plan?), component audit (are the parts right?), and final review (is the whole thing ready?). It catches what your eyes skip after staring at the same screen for hours.

## Skills

### Design

| Skill | What It Does |
|---|---|
| [`/ui-baseline`](./skills/design/ui-baseline/SKILL.md) | Specific design values and rules: typography, color, spacing, shadows, icons, buttons, dark mode, animation. The numbers your agent needs. |
| [`/anti-patterns`](./skills/design/anti-patterns/SKILL.md) | 84 "never do" rules across 12 categories with a 9-gate decision flow. Catches mistakes before they ship. |
| [`/design-review`](./skills/design/design-review/SKILL.md) | 3-phase review checklists: pre-design, component audit, final review. Structured quality gate before shipping. |

## How These Were Built

These aren't opinions. They're convergence analysis.

We pulled transcripts from 8 top UI/UX YouTube educators (Kole Jain, Juxtopposed, Tim Gabe, Gary Simon, Simplilearn, Andres The Designer), cross-referenced them with Apple HIG, Google Material Design, and 20+ production design tools, then tagged every principle by how many independent sources agree:

- **Universal (6+):** Non-negotiable. Every source agrees.
- **Strong (4-5):** Broad consensus. Safe defaults.
- **Moderate (2-3):** Context-dependent. Worth knowing.
- **Outlier (1):** Single-expert insight. High value, apply with judgment.

The result is a design system where every rule has receipts.

## The 6 Non-Negotiable Rules

These have universal convergence (6+ independent sources):

1. **Visual hierarchy** through size, position, and color contrast
2. **Consistent components** -- same corner radius, icon style, spacing values
3. **Systematic spacing** -- 4/8-point grid, no random pixel values
4. **Color with purpose** -- 60/30/10 ratio, semantic colors
5. **Every interaction gets a response** -- 8 states minimum
6. **User intent before visual design** -- map the flow before touching pixels

## Key Numbers

| What | Value |
|---|---|
| Font families | 1 (max 2) |
| Font sizes | Max 4-6 |
| Font weights | Max 2-3 |
| Header letter-spacing | -2% to -3% |
| Header line-height | 110-120% |
| Color ratio | 60% neutral / 30% complement / 10% brand |
| Spacing grid | 4pt or 8pt |
| Button padding | 2:1 width:height |
| Icon size | = font line-height |
| Mobile tap target | 44px minimum |

## License

MIT
