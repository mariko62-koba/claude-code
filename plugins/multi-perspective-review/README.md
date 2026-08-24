# Multi-Perspective Review

Analyze an idea, decision, plan, or document from several independent perspectives at the same time, then get one synthesized report — instead of a single pass that quietly picks one point of view.

## Why

A single review pass tends to reason from one implicit angle at a time. This plugin makes the angles explicit and runs them in parallel: each perspective analyzes the topic on its own (unaware of what the others are saying), and a separate synthesis step then finds where they agree, where they genuinely conflict, and what to do about it.

This is intentionally not limited to code review — it works for business decisions, product plans, written proposals, or a PR/diff, since the perspectives and topic are just inputs.

## Usage

```
/multi-perspective-review <topic, or a file/directory/PR reference> [--perspectives "a, b, c"] [--preset business|technical|product]
```

Examples:

```
/multi-perspective-review Should we move our support team to a 4-day work week?

/multi-perspective-review src/payments/checkout.ts --preset technical

/multi-perspective-review docs/product-plan.md --perspectives "target users, sales team, support team, engineering effort"
```

If no `--preset` or `--perspectives` is given, the command picks the **general** preset (Opportunity, Risk, Stakeholder, Feasibility, Long-term) unless the input is clearly code, in which case it explains its choice.

## Contents

- **Command:** `/multi-perspective-review` — orchestrates the whole flow: picks perspectives, gathers context, fans out analysis, and requests a synthesis
- **Agents:**
  - `perspective-analyst` — analyzes the topic from exactly one assigned perspective (run once per perspective, in parallel)
  - `perspective-synthesizer` — combines all the perspective analyses into one report: agreement, real tradeoffs, open questions, and a concrete recommendation

## Presets

| Preset | Perspectives |
|---|---|
| `general` (default) | Opportunity, Risk/Skeptic, Stakeholder/User, Feasibility, Long-term/Strategic |
| `business` | Customer value, Revenue/cost, Competitive positioning, Operational risk, Legal/compliance |
| `technical` | Correctness/bugs, Security, Performance/scalability, Maintainability, Backward compatibility |
| `product` | User needs, Usability, Scope/effort tradeoff, Metrics, Edge cases |

You can always override with `--perspectives "a, b, c"` for a fully custom set.
