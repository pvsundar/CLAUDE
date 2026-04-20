# Skill: academic-docx

## Description

Create, edit, and format `.docx` manuscripts for academic journal and conference submissions. Covers the full lifecycle from Quarto project scaffolding through rendering to post-render formatting polish.

## Trigger

Activate this skill when the user:

- Asks to create, edit, or format a `.docx` for journal or conference submission
- Mentions APA-style tables, Aptos/Calibri font compliance, or academic manuscript formatting
- Wants to render a Quarto (`.qmd`) project to `.docx`
- Needs post-render `.docx` fixes (table shading, font fallback, figure placement)

## Capabilities

### 1. Create

Scaffold a Quarto `.qmd` project targeting `.docx` output with journal-appropriate YAML front matter:

- Title, authors with affiliations and ORCID, corresponding-author metadata
- Abstract and keywords
- `format: docx` with a reference doc (`reference-doc: custom-reference.docx`) for style inheritance
- Bibliography file (`references.bib`) and CSL citation style
- Cross-reference configuration for figures, tables, and equations

### 2. Edit

Modify manuscript content and structure:

- Sections, headings, and subheadings following journal guidelines
- Author metadata, affiliations, and correspondence details
- In-text citations (`@key`) and reference list
- Cross-references (`@fig-`, `@tbl-`, `@eq-`)
- Figure/table captions and notes

### 3. Format

Apply journal-compliant formatting via the Quarto reference doc and YAML options:

- **Body font**: Aptos or Calibri, 11 pt
- **Tables**: APA 7th-edition style — no vertical rules, horizontal borders on header and footer only, left-aligned text columns, right-aligned numeric columns, table notes below
- **Headings**: APA-style levels (bold, italic, indentation per level)
- **Line spacing**: Double-spaced body text, single-spaced tables and figure captions
- **Margins**: 1 inch on all sides
- **Page numbers**: Top-right header

### 4. Render

Run the Quarto rendering pipeline:

```bash
quarto render manuscript.qmd --to docx
```

Validate output exists and is non-empty before proceeding to post-processing.

### 5. Post-process

Invoke the existing **docx-formatting** pipeline (located at `manuscript-kit/docx-formatting/`) to apply fine-grained `.docx` XML-level fixes that Quarto cannot handle natively:

- Table cell shading and border adjustments
- Font fallback for special characters
- Figure anchoring and text-wrap settings
- Running header / short title insertion
- Final compliance checks against journal requirements

This step calls the R scripts in `docx-formatting/` — see that skill's own `SKILL.md` for detailed usage of the `/format-docx` command.

## Relationship to `docx-formatting`

| Skill | Role | Scope |
|---|---|---|
| **academic-docx** (this skill) | Orchestrator | Full lifecycle: create, edit, format, render, post-process |
| **docx-formatting** | Post-render polisher | Narrow: run R scripts on an already-rendered `.docx` via `/format-docx` |

`academic-docx` calls `docx-formatting` as its final step. The two do not conflict or overlap — `docx-formatting` handles XML-level tweaks that sit outside Quarto's rendering scope.

## Workflow Summary

```
[User request] 
    --> 1. Scaffold / edit .qmd
    --> 2. Configure YAML + reference doc
    --> 3. quarto render --to docx
    --> 4. /format-docx  (docx-formatting pipeline)
    --> 5. Deliver formatted .docx
```

## Prerequisites

- **Quarto** installed and on PATH
- **R** with required packages for the `docx-formatting` scripts (e.g., `officer`, `xml2`)
- A `custom-reference.docx` template with Aptos/Calibri styles pre-configured
- The `docx-formatting` skill available at `manuscript-kit/docx-formatting/`
