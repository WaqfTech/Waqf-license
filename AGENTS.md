# AGENTS.md: Waqf-license

If `~/.agents/AGENTS.md` exists on the local machine, read it first; its rules
apply here too. This file defines two workflows:

1. Agentic License Selector: when a user asks you to help choose or apply a
   Waqf-DPL 1.0 license to their software, book, dataset, audio, video, or
   design work.
2. Repository Maintenance: when editing the legal texts in this repository.

## 1. Agentic License Selector Workflow

Translate the Waqif's intent into one of the 7 standalone license files through
a 4-step workflow. Ask the interview questions before selecting a file whenever
any of the three core axes (derivatives, commercial use, copyleft) is unstated.

## Step 1: Interview the Waqif (3 Core Questions + 1 Optional)

Ask the Waqif only the unresolved questions below in plain Arabic or English:

1. Derivatives (التعديل والاشتقاق): Do you allow others to modify, translate,
   or build upon the work, or must it stay intact in its exact original form?
2. Commercial Use (الاستخدام التجاري): Do you allow commercial use, or restrict
   the work to non-profit, charitable, educational, da'wah, and personal use?
3. Copyleft / Viral Continuity (إلزام المشتقات بالوقف): Ask only when
   derivatives are allowed. Must derivative works be distributed under the
   exact same Waqf license, or may recipients license their additions freely
   with attribution?
4. Custom Condition (شرط خاص إضافي للواقف): Do you want to add a specific
   custom condition (for example, limiting use to orphanages or Quran schools)?

Completion criterion: All applicable answers (Questions 1 to 4) are explicitly
confirmed by the Waqif.

## Step 2: Map Answers to the Decision Matrix

Select the base level (Levels 1 to 6) and locale folder (`ar/` for the
authoritative Arabic original, or `en/` for the English translation) from the
confirmed answers:

| Derivatives | Commercial | Copyleft | Chosen Level & File                        |
| ----------- | ---------- | -------- | ------------------------------------------ |
| Allowed     | Allowed    | No       | Level 1: `{ar,en}/WaqfDPL-Isnad-1.0.md`    |
| Allowed     | Allowed    | Yes      | Level 2: `{ar,en}/WaqfDPL-Mulzim-1.0.md`   |
| Allowed     | Forbidden  | No       | Level 3: `{ar,en}/WaqfDPL-Khayri-1.0.md`   |
| Allowed     | Forbidden  | Yes      | Level 4: `{ar,en}/WaqfDPL-Khayri-Mulzim-1.0.md` |
| Forbidden   | Allowed    | N/A      | Level 5: `{ar,en}/WaqfDPL-Mahfudh-1.0.md`  |
| Forbidden   | Forbidden  | N/A      | Level 6: `{ar,en}/WaqfDPL-Khayri-Mahfudh-1.0.md` |

If the Waqif answered "No" to Question 4 (Custom Condition), the base file
above is the final license file. If the Waqif answered "Yes" to Question 4,
proceed to Step 3 using `{ar,en}/WaqfDPL-Muqayyad-1.0.md` (Level 7) wrapped
around the chosen base level (1 to 6).

Completion criterion: A single base level (1 to 6) and final file path in `ar/`
or `en/` are identified.

## Step 3: Validate Level 7 Custom Condition (When Applicable)

When using `{ar,en}/WaqfDPL-Muqayyad-1.0.md`, check the custom condition
against the two structural consistency rules before writing the file:

- Commercial Rule: A custom condition that restricts commercial use requires a
  non-commercial base level (Level 3, 4, or 6). If the user picked Level 1, 2,
  or 5, switch the base level to Level 3, 4, or 6 respectively.
- Derivatives Rule: A custom condition that restricts modification,
  translation, or excerpting requires a preserved base level (Level 5 or 6).
  If the user picked Level 1 to 4, switch the base level to Level 5 or 6.
- GPL Interop Check: If the target project links with GPL-licensed code, warn
  the user that GPL forbids extra restrictions beyond GPL terms, and direct
  them to `https://waqftech.org/license/faq#gpl-and-prohibited-use`.

Completion criterion: The custom condition passes both structural consistency
rules and the two bracketed placeholders in Section 2 of
`{ar,en}/WaqfDPL-Muqayyad-1.0.md` are filled with concrete text.

## Step 4: Materialize the License in the Target Project

Apply the chosen license to the user's project or content folder after owner
approval. Only the copyright holder can apply or change a license.

1. Copy the selected `ar/WaqfDPL-<Level>-1.0.md` or
   `en/WaqfDPL-<Level>-1.0.md` file to `LICENSE.md` (or `LICENSE`) in the
   target root.
2. Insert the Arabic or English license notice block into the target
   `README.md` or copyright page, linking to the canonical production URL
   `https://waqftech.org/license`:

```markdown
هذا العمل هو وَقْفٌ لله تعالى تحت شروط رُخصة وَقْف الرَّقْمِيَّة العامَّة -
الإصدار الأول: <Level Name> (<Level Identifier>).
للاطلاع على نص الرخصة وشرحها: https://waqftech.org/license
```

```markdown
This work is an endowment (waqf) dedicated to God Almighty under the terms of
the Waqf Digital Public License - Version 1.0: <Level Name> (<Level Identifier>).
Full license text and guide: https://waqftech.org/en/license
```

3. If the target has package metadata (`package.json`, `pyproject.toml`,
   `Cargo.toml`), set the license field to
   `LicenseRef-WaqfDPL-<Level>-1.0`.
4. Create `WAQF-DPL.jsonc` in the target root next to `LICENSE.md`. It is the
   machine-readable declaration of the same license. Use
   `https://waqftech.org/schemas/waqf-dpl-1.0.json` as `$schema` and include
   exactly these fields:
   - `$schema`: `https://waqftech.org/schemas/waqf-dpl-1.0.json`.
   - `schemaVersion`: `1`.
   - `licenseLevel`: the exact level identifier from the decision matrix, such
     as `WaqfDPL-Mulzim 1.0`.
   - `licensor`: the natural or legal person that owns the rights (the Waqif).
   - `effectiveDate`: the date the license takes effect in `YYYY-MM-DD` form.
   - `licenseFile`: relative path to the copied license file, normally
     `LICENSE.md`.
   - `licenseUrl`: `https://waqftech.org/license/1.0`.
   - `licenseEvidenceUrl`: direct public link to the license file, such as
     `https://github.com/<owner>/<repo>/blob/main/LICENSE.md`.
   - `work`: an object containing `name` (1 to 120 characters), `repo` (public
     repository URL), and `site` (public project URL).

   Standard-level example:

```jsonc
{
  "$schema": "https://waqftech.org/schemas/waqf-dpl-1.0.json",
  "schemaVersion": 1,
  "licenseLevel": "WaqfDPL-Mulzim 1.0",
  "licensor": "Example Foundation",
  "effectiveDate": "2026-12-22",
  "licenseFile": "LICENSE.md",
  "licenseUrl": "https://waqftech.org/license/1.0",
  "licenseEvidenceUrl": "https://github.com/example/project/blob/main/LICENSE.md",
  "work": {
    "name": "Example Project",
    "repo": "https://github.com/example/project",
    "site": "https://example.org"
  }
}
```

   For `WaqfDPL-Muqayyad 1.0`, also include `baseLevel` (one of the six
   standard level identifiers) and `customCondition` (the concrete condition,
   with no bracketed placeholders). Omit both fields for every other level.
   Comments are allowed, but the file must parse as JSONC and must not contain
   extra fields, secrets, submitter emails, or private URLs. Replace every
   example value with the project's real facts. Keep `WAQF-DPL.jsonc` in sync
   with `LICENSE.md` whenever the license, owner, or work URLs change.

Completion criterion: `LICENSE.md` exists in the target root with no unfilled
`[...]` placeholders, the notice block is present in the target README or
copyright page, package metadata uses the matching license reference when
present, and `WAQF-DPL.jsonc` exists in the target root, validates against the
published schema, contains no unfilled placeholders, and states the same level
and condition as `LICENSE.md`.

## 2. Repository Maintenance Rules

When editing files inside `WaqfTech/Waqf-license`:

- Locale Folders: `ar/` holds the 7 authoritative Arabic license files and
  `en/` holds the 7 English translations using identical canonical filenames
  (`WaqfDPL-<Level>-1.0.md`).
- Pure Legal Terms Only: Every `ar/WaqfDPL-*-1.0.md` and `en/WaqfDPL-*-1.0.md`
  file contains only binding legal clauses (Title, Preamble, Section 1
  Definitions, Section 2 Grant and Conditions for that single level, and
  Section 3 General Provisions).
- Commentary in README and Web UI: Place introductory framing, level
  comparisons, and application guides in [README.md](./README.md),
  [README.en.md](./README.en.md), and on `waqftech.org/license`.
- Uniform Shared Clauses: Any edit to the Preamble, Section 1 Definitions, or
  Section 3 General Provisions must be applied identically across all 7 files
  in `ar/` and all 7 files in `en/` in the same commit.
- RTL Markdown Tables: Wrap Arabic Markdown tables in `<div dir="rtl">` (with a
  blank line after `<div dir="rtl">`) and use `---:` column separators so GitHub
  renders columns right-to-left.
