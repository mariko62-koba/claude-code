---
description: "Analyze a topic from multiple independent perspectives in parallel, then synthesize the results"
argument-hint: "<topic or file/PR reference> [--perspectives \"a, b, c\"] [--preset business|technical|product]"
allowed-tools: ["Task", "Read", "Glob", "Grep", "Bash(git diff:*)", "Bash(git log:*)"]
---

Run a multi-perspective review of the following input:

**Input:** "$ARGUMENTS"

The input may be free text (an idea, a plan, a decision to make, a piece of writing), or a reference to something in the repo (a file path, a directory, a diff, a PR). If it looks like a path or PR reference, read/inspect it first so the perspectives have real material to analyze instead of just a label.

## Step 1 — Determine the perspective set

Parse `$ARGUMENTS` for an explicit `--perspectives "a, b, c"` list or a `--preset <name>` flag.

- If `--perspectives` is given, use exactly those, split on commas, trimmed.
- Else if `--preset` is given, use the matching set below.
- Else, pick whichever preset best fits the input (default to **general** if unsure), and briefly say which one you picked and why.

**Preset: general** (default — works for ideas, decisions, plans, documents)
1. Opportunity — the upside, what this unlocks, the strongest case in favor
2. Risk / Skeptic — what could go wrong, failure modes, weak assumptions, what a critic would attack first
3. Stakeholder / User — who is affected and how, usability, communication, second-order human impact
4. Feasibility — cost, effort, resourcing, technical/practical constraints, what actually has to happen to execute this
5. Long-term / Strategic — second-order effects, precedent this sets, whether it still looks good in a year

**Preset: business**
1. Customer value
2. Revenue / cost impact
3. Competitive positioning
4. Operational risk
5. Legal / compliance

**Preset: technical** (code, architecture, PRs)
1. Correctness / bugs
2. Security
3. Performance / scalability
4. Maintainability / simplicity
5. Backward compatibility / migration risk

**Preset: product**
1. User needs / jobs-to-be-done
2. Usability
3. Scope / effort tradeoff
4. Metrics / how we'd know it worked
5. Edge cases and failure states

You may lightly adapt preset labels to the specific input (e.g. rename "Legal / compliance" to something more specific) but keep the count reasonable — 4 to 6 perspectives. More than 6 dilutes signal; fewer than 3 isn't really "multi-perspective."

## Step 2 — Gather context once

Before launching any subagents, read/inspect whatever the input references (file, diff, directory) yourself, so you can hand every subagent the same concrete material instead of having each one re-discover it. Keep this to what's needed to understand the topic — don't over-explore.

## Step 3 — Launch perspective analyses in parallel

For each perspective in the set, launch one `perspective-analyst` agent **in parallel** (single message, multiple Task calls — not sequential). Give each one:
- The topic/material gathered in Step 2 (same for all of them)
- Its one assigned perspective, clearly labeled, and nothing about the other perspectives
- A reminder that it should argue strictly from that lens per its own instructions

## Step 4 — Synthesize

Once all perspective analyses return, launch one `perspective-synthesizer` agent with the original topic and the full set of perspective analyses. Do not synthesize yourself — the synthesizer agent's whole job is to do this well.

## Step 5 — Present

Output the synthesizer's report to the user as-is. Do not add your own extra commentary on top of it — if you think something important was missed, say so briefly after the report rather than editorializing inside it.
