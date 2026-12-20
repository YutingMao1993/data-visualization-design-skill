# Data Visualization Design Skill

An English-language AI skill for chart selection, dashboard design specifications, and reviewing existing visualizations.

Inspired by UX Magazine's [The Ultimate Data Visualization Handbook for Designers](https://uxmag.medium.com/the-ultimate-data-visualization-handbook-for-designers-efa7d6e0b6fe), published April 8, 2025. It briefly synthesizes design principles and adds an actionable workflow. Statistical definitions are checked against seaborn documentation, with additional guidance from ONS and W3C. Sources are linked alongside the relevant rules.

## Files

```text
data-visualization-design/
├── SKILL.md                    # Trigger conditions and operational guidance
├── agents/openai.yaml          # Codex display metadata and default prompt
├── references/chart-guide.md   # Chart selection and statistical definitions
└── README.md                   # Usage and GitHub upload instructions
```

## Usage

Place the complete folder in Codex's `~/.codex/skills/` directory. If you use a custom `CODEX_HOME`, use its `skills/` subdirectory instead. Keep the folder name `data-visualization-design`. Other agents supporting `SKILL.md` can import it according to their installation conventions. This package requires no external tool dependencies.

Example prompts:

```text
Use $data-visualization-design to choose a chart comparing channel conversion
rates in this CSV. Check denominators and sample sizes first, then specify
the chart, sorting, labels, and exceptional states.
```

```text
Use $data-visualization-design to review this dashboard screenshot.
Rank potential misreadings by impact and suggest minimal changes.
Separate visible issues from items requiring verification.
```

```text
Use $data-visualization-design to implement a monthly revenue trend chart
in the current project. Reuse the existing component library, handle missing
months, and provide a data table and text description.
```

## Uploading to GitHub

For a standalone repository, place this folder's contents at the repository root, preserving the `agents/` and `references/` subdirectories.

For an existing skills repository, add the entire `data-visualization-design/` folder to its skills directory. Upload the source files; the ZIP is only a convenient distribution package.

This package contains neither the article's full text nor its illustrations. Attribution does not imply endorsement. The workflow and checks are extensions written for agent use, not a section-by-section summary of the original article.
