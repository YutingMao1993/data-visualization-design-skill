---
name: data-visualization-design
description: "Choose visualizations, define design specifications, and review charts, dashboards, and data reports for misleading presentation. Use for chart selection, data presentation, and improving existing charts; not for general page styling unrelated to data."
---

# Data Visualization Design

Turn the user's question into a chart plan that guides design or implementation. Use the user's language and preserve the existing design system and delivery format.

## Design Principles

Start with the audience and task; reduce visual noise; compare equivalent measures; keep encodings consistent; provide context; accommodate different ways of perceiving and interacting; and plan maintenance around the update cadence. These principles are distilled from the [UX Magazine article](https://uxmag.medium.com/the-ultimate-data-visualization-handbook-for-designers-efa7d6e0b6fe). The workflow below extends them into practical agent instructions.

## Workflow

### 1. Establish the Question and Data

Extract the audience, intended decision, data granularity, field definitions, time range, and output medium from the supplied files, screenshots, and context. Do not ask for information already available.

Check conditions that affect interpretation: denominators, aggregation, missing values, duplicates, time zones, currencies, and sample sizes. Distinguish zero, unknown, and not applicable. If essential definitions are missing, identify what is needed and provide a conditional proposal where useful. When working from a screenshot, separate visible issues from claims that require underlying data.

Do not invent business findings. Label demonstration data as examples. Observing a change does not establish its cause; causal explanations in annotations need evidence.

### 2. Choose the Representation

Identify whether the main task is looking up values, comparing, tracking change, or examining composition, distribution, relationships, or structure. Read [Chart Selection and Statistical Notes](references/chart-guide.md) when selecting a chart or reviewing its suitability.

Recommend one primary approach and explain how it answers the question. Offer alternatives only when the tradeoff changes interpretation or usability. Preserve the intent behind a requested chart; if it cannot represent the available data, explain the specific limitation and suggest the smallest useful adjustment.

### 3. Define an Implementable Specification

Include the details relevant to the task; simple requests do not need a full template:

- Data mapping: fields mapped to position, length, color, or size, with aggregation and sorting rules.
- Reading rules: units, precision, axis ranges, baselines, and filter scope. Ordinary bars encoding magnitude through length start at zero. Line charts may use a narrower range with clear ticks. See the [article's bar and line chart sections](https://uxmag.medium.com/the-ultimate-data-visualization-handbook-for-designers-efa7d6e0b6fe).
- Information hierarchy: use a title that frames the question. Write a takeaway title only when the data supports it. Keep essential labels visible and place details in supporting views when appropriate.
- Interaction: specify filtering, selection, reset, and detail behavior. Update titles, denominators, and data tables together after filtering. Do not add decorative interactions when none are needed.
- Runtime states: distinguish loading, no data, no filter results, request failure, and stale data. Adding categories must not change the meaning of existing categories.

For complex charts, provide a short description plus detailed text or a data table conveying essential values, relationships, and trends. Avoid generic descriptions such as “a chart.” Follow the [W3C complex images guidance](https://www.w3.org/WAI/tutorials/images/complex/). Interactive implementations should also make hover information available to keyboard and touch users.

### 4. Verify and Deliver

For a proposal, deliver the selection rationale and necessary specifications. When implementation is requested, produce the artifact with the current project's tools. For reviews, report “location → observation → possible misreading → proposed change,” prioritizing issues that could change a decision.

Perform checks appropriate to the available artifact:

- With source data: spot-check displayed values, aggregations, percentage denominators, and consistency before and after filtering.
- With a runnable artifact: inspect the actual rendering; check long labels, narrow screens, negative values, all-zero values, and missing data; verify essential interactions.
- With a design only: inspect visible encodings and layout, list unverified data and behavior, and do not claim runtime tests were performed.

Summarize the choice, its basis, completed checks, and remaining limitations. Keep internal verification details out of the product interface.

## Tools and Source Boundaries

Do not require a particular chart library or paid plugin. Prefer the user's existing tools. Check current official documentation for plugin pricing, compatibility, or features instead of carrying forward historical claims from the article.

This skill combines a brief synthesis of design principles with original operational guidance. It does not reproduce the article's illustrations or full text. Statistical clarifications and their sources appear in the [reference guide](references/chart-guide.md).
