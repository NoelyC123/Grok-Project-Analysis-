# Unitas-GridFlow — Read First Project Overview

## Purpose of this pack

This pack is the current live review pack for **Unitas-GridFlow**.

It is intended to give an AI system a complete, current, and fair understanding of:

- what the project is
- why it exists
- what has already been built
- what the current development phase is
- what the likely next steps are
- whether the project is strong, weak, realistic, commercially useful, or misguided

This pack is designed for **critical review**, not just encouragement.

---

## Project identity

**Unitas-GridFlow** is a narrow pre-CAD QA and compliance tool for UK electricity network survey-to-design handoffs.

It is intended to act as a structured validation gate between field survey outputs and office-based design / CAD work.

The system currently focuses on:

- survey CSV intake
- column/schema normalisation
- DNO-specific QA rules
- issue generation
- map and PDF outputs
- test-backed incremental development

Short version:

**A DNO survey compliance gatekeeper**

---

## Why this project exists

This project did not begin as a software-first idea.

It came from direct real-world exposure to repeated workflow failures in the survey-to-design handoff, especially in electricity / overhead line workflows.

The key observed problem was:

- the process technically worked
- but it worked inefficiently

Important information was often:

- messy
- incomplete
- inconsistently structured
- partly digital, partly handwritten
- discovered to be defective too late in the process

The core insight was:

**The biggest inefficiency often sits in the handoff between survey and design, not in the engineering design itself.**

The project exists to improve that handoff.

---

## What the project is meant to do

The intended role of the tool is to:

- inspect incoming survey data
- normalise it into something more consistent
- validate key fields and relationships
- apply DNO-style rulepacks
- catch real-world data issues early
- stop poor data reaching design/CAD unchecked
- create cleaner, more trustworthy design-ready inputs

It is intentionally narrow.

It is **not** intended to be:

- a full design platform
- a general construction suite
- a broad GIS ecosystem replacement
- a speculative “AI for everything” product

---

## Current repo philosophy

This is a **fresh-start project** from a delivery perspective.

Older historical material exists, but this pack is focused on the **current live project state**.

The current working truth should be taken from:

- the control layer files
- the live README / CHANGELOG
- the deeper context file
- the key live code/test files

---

## Current status at time of this pack

At the time of this pack, the project has:

- a working local MVP
- multiple DNO rulepacks
- QA rule execution logic
- test coverage for core QA/intake behaviour
- Phase 1 completed (meaningful QA rule improvements)
- Phase 2A completed (initial CSV column name normalisation improvements)
- a disciplined control-layer-driven workflow
- a narrow, intentionally practical product direction

The project is no longer just a vague idea. It now has real implementation and structure.

---

## What this review should focus on

Please assess:

1. whether this project is genuinely valuable
2. whether the problem is real and expensive enough
3. whether the current scope is sensible
4. whether the current roadmap makes sense
5. whether the implementation direction is aligned with the real-world use case
6. whether this could realistically become:
   - a useful internal tool
   - a consultancy leverage asset
   - a niche software product
7. what the biggest risks or misconceptions are
8. what the strongest opportunities are

Please be honest and critical where needed.

This review is intended to be useful, not flattering.
