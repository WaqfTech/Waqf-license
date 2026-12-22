# AGENTS.md: Waqf-license

If `~/.agents/AGENTS.md` exists on the local machine, read it first; its rules
apply here too.

This is the single canonical agent guide for the full Waqf-DPL cycle:

1. choose and apply a Waqf-DPL 1.0 license (Steps 1 to 4),
2. write the matching `WAQF-DPL.jsonc` manifest (Step 4),
3. optionally submit the work to the Awesome Waqf directory at
   https://waqftech.org/directory (Steps 5 to 9).

If the owner only asks for licensing, stop after Step 4. Only prepare a directory
submission when the owner wants to list the work. Repository maintenance rules
are at the end.

## Full-cycle hard rules

- Do not invent the license level, license evidence URL, project URL, repository
  URL, submitter name, or submitter email.
- Never choose or apply a license on the owner's behalf without their explicit
  answers and approval. Only the copyright holder can decide to relicense a
  work.
- `WAQF-DPL.jsonc` is a declared manifest, not proof. It must match
  `LICENSE.md` and the live public repository. Validate it against
  https://waqftech.org/schemas/waqf-dpl-1.0.json.
- Only the project owner or an authorized maintainer may add or change
  `WAQF-DPL.jsonc`. Ask for explicit approval before writing it into their
  repository. It is public: never include submitter email, secrets, or private
  information in it.
- Do not submit a project to the directory until it is actually licensed under
  Waqf-DPL and its `LICENSE.md` states the exact level. A footer or README
  saying "Waqf-DPL 1.0" is not the exact level or the evidence URL.
- Only the project owner or an authorized maintainer may submit. Never submit a
  third-party project as a test, on behalf of an unwilling owner, or with
  placeholder contact details. Use the real owner or authorized maintainer
  email; WaqfTech addresses are valid for WaqfTech-owned projects.
- WaqfTech-owned projects are eligible for the directory. Use the real WaqfTech
  owner or maintainer contact and the exact license level from its `LICENSE.md`;
  also keep the first-party portfolio at https://waqftech.org/projects in sync.
- Never use the production submission endpoint for third-party QA, demos, or
  fixtures. Use local tests or staging first; if a live check needs a real
  project, use a WaqfTech-owned project with its real contact and license
  evidence.
- Never include secrets, private repository URLs, private IPs, localhost, URL
  shorteners, or tracking-redirect links in the submission.
- Never commit the submitter's email or any submission body to Git. Submit only
  public facts except the private submitter email, which is used only for
  review follow-up and is not published.
- Do not bypass Cloudflare Turnstile on the browser form. A Turnstile token
  must come from the live form session; never fabricate, replay, or reuse it.
- For agentic API submission, use the owner email handshake. Never use someone
  else's email or code, never share an API key, and never put it in a URL.
- A successful response means `pending review`, not published. Do not add the
  project to the README, the directory, or any public list yourself.
- If the API returns `409 CONFLICT`, the project URL is already in the
  directory. Stop and tell the owner instead of creating a duplicate.

## Part A: Agentic License Selector Workflow (Steps 1 to 4)

Translate the Waqif's intent into one of the 7 standalone license files through
a 4-step workflow. Ask the interview questions before selecting a file whenever
any of the three core axes (derivatives, commercial use, copyleft) is unstated.

## Step 1: Interview the Waqif (3 Core Questions + 1 Optional)

Ask the Waqif only the unresolved questions below in plain Arabic or English.
When the agent environment provides an interactive question or single-choice
tool (for example `AskUserQuestion`, `ask_user`, or a similar native UI), use it
for these questions and for the conditional follow-up text. Otherwise ask in
plain text. Never fake an interactive UI, and never infer an answer or default.
Skip questions that do not apply.

1. Derivatives (التعديل والاشتقاق): Choose one option: allow others to modify,
   translate, or build upon the work, or require it to stay intact in its exact
   original form.
2. Commercial Use (الاستخدام التجاري): Choose one option: allow commercial use,
   or restrict the work to non-profit, charitable, educational, da'wah, and
   personal use.
3. Copyleft / Viral Continuity (إلزام المشتقات بالوقف): Ask only when
   derivatives are allowed. Choose one option: derivative works must be
   distributed under the exact same Waqf license, or recipients may license
   their additions freely with attribution.
4. Custom Condition (شرط خاص إضافي للواقف): Choose one option: no custom
   condition, or yes and provide the specific condition text (for example,
   limiting use to orphanages or Quran schools).

If an interactive tool is available, present Questions 1 to 4 as single-choice
questions with the two options above and add a free-text follow-up when the
answer to Question 4 is yes. Do not show the Question 3 choices when the answer
to Question 1 is that derivatives are not allowed.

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
5. After owner approval, propose adding repository topics for discoverability:
   use `waqf-dpl` as the canonical topic, and optionally add `waqf-license` as a
   broader secondary topic. Never add or change repository topics without owner
   approval. Repository topics are repository metadata; do not put them in
   `WAQF-DPL.jsonc`.

Completion criterion: `LICENSE.md` exists in the target root with no unfilled
`[...]` placeholders, the notice block is present in the target README or
copyright page, package metadata uses the matching license reference when
present, and `WAQF-DPL.jsonc` exists in the target root, validates against the
published schema, contains no unfilled placeholders, and states the same level
and condition as `LICENSE.md`.

## Part B: Directory Submission Workflow (Steps 5 to 9)

Do not start this part unless the owner explicitly wants to submit the work to
the Awesome Waqf directory at https://waqftech.org/directory. Licensing the work
is complete after Step 4.

## Step 5: Verify the license and manifest

Inspect the project's public repository for `LICENSE`, `LICENSE.md`,
`WAQF-DPL.jsonc`, license notices, and package metadata. Then classify the work:

- **Already Waqf-DPL:** confirm the exact level from `LICENSE.md` and its direct
  public `licenseEvidenceUrl`. Parse `WAQF-DPL.jsonc` (JSONC comments are
  allowed), validate it against
  https://waqftech.org/schemas/waqf-dpl-1.0.json, and require its
  `licenseLevel`, Muqayyad `baseLevel` and `customCondition`, `licenseFile`, and
  `licenseEvidenceUrl` to match `LICENSE.md` and the live repository. Require
  `work.name`, `work.repo`, and `work.site` to match the public project. For
  `WaqfDPL-Muqayyad 1.0`, confirm the base level and custom condition are
  complete and the license text has no bracketed placeholders. If the manifest
  is missing, offer to create it from the verified facts using Step 4, show it
  to the owner, and get approval before writing it. If the manifest is invalid
  or conflicts with `LICENSE.md`, stop and fix it before continuing. Record the
  level, evidence URL, and manifest fields, then go to Step 6.
- **Not Waqf-DPL or unlicensed:** do not submit the project yet. Tell the owner
  its current license status in plain language, then complete Steps 1 to 4 with
  the owner's explicit approval. After both `LICENSE.md` and `WAQF-DPL.jsonc`
  exist with the exact matching level, re-check them and go to Step 6. If the
  owner declines, stop.
- **Different license and the owner cannot or will not relicense:** stop. Do not
  submit the project to the directory.

Show the owner the current license assessment and, when applicable, the
recommended Waqf-DPL level, manifest, and adoption steps before editing their
repository or preparing the directory payload.

When the work is already listed and its license or public links change, read
`WAQF-DPL.jsonc` first, then verify it against `LICENSE.md` and the live
repository. Do not create a duplicate submission; `409 CONFLICT` means the
project is already listed. Tell the owner to request the update through
salam@waqftech.org or the existing entry's review contact, stating exactly what
changed. Description, category, languages, tags, and story still come from the
repository, public site, and owner, not from the manifest.

## Step 6: Collect and verify facts

Inspect only the project repository and public pages, not secret files. Use
`WAQF-DPL.jsonc` for the work name, repository, project site, license level,
and license evidence, then verify those values against the live repository.
Gather:

| Field | Required | Rule |
| --- | --- | --- |
| `name` | yes | 1..120 characters, the public project name; prefer `work.name` from `WAQF-DPL.jsonc` and confirm it matches the repo/site |
| `url` | yes | Public HTTP(S) project URL, max 500 chars; prefer `work.site` from `WAQF-DPL.jsonc` |
| `repoUrl` | yes | Public repository URL, max 500 chars; prefer `work.repo` from `WAQF-DPL.jsonc` |
| `descriptionAr` | yes | Arabic description, 1..600 chars, plain text |
| `descriptionEn` | no | English description, max 600 chars, plain text |
| `category` | yes | One slug from the category list below |
| `licenseLevel` | yes | Exact Waqf-DPL level from `WAQF-DPL.jsonc` and `LICENSE.md` |
| `licenseEvidenceUrl` | yes | Direct public link proving that level; use `licenseEvidenceUrl` from `WAQF-DPL.jsonc` when present and verify it resolves |
| `languages` | yes | 1..8 codes from the language list below |
| `tags` | yes | 1..8 slugs from the tag list below |
| `story` | no | Optional object: five story fields plus up to 8 features |
| `submitterName` | yes | 1..100 chars, owner or authorized maintainer |
| `submitterEmail` | yes | Owner's or authorized maintainer's valid email, 3..254 chars, private |
| `ownershipConfirmed` | yes | Must be `true`; confirm only after the owner explicitly permits submission |
| `company` | yes | Must be the empty string `""` (honeypot) |
| `turnstileToken` | path | Required for the browser/Turnstile path; omit with a Bearer API key |

Descriptions must be plain text: no HTML tags (`<` or `>`), no control
characters, no marketing filler.

### Optional project story

The detail page can show a richer story. Every field is optional; leave them
out when the owner does not provide them. WaqfTech can draft them from the
public repository during manual review. Fill only facts supported by the
repository, docs, or public site; never invent metrics or claims.

- `story.whyBuilt` (<=1000 chars): لماذا بُني هذا المشروع؟
- `story.problem` (<=1000 chars): الحاجة والمشكلة
- `story.statusQuo` (<=1000 chars): تحدي الواقع القائم
- `story.engineeringAnswer` (<=1000 chars): الجواب الهندسي
- `story.architecture` (<=1000 chars): الحل التقني والمعماري
- `story.features` (<=8 items, each <=240 chars): المواصفات والوظائف الرئيسية

Plain text only, same markup ban and control-character rules as descriptions.

### Waqf-DPL levels

Use the exact string declared by the project's license file:

- `WaqfDPL-Isnad 1.0`
- `WaqfDPL-Mulzim 1.0`
- `WaqfDPL-Khayri 1.0`
- `WaqfDPL-Khayri-Mulzim 1.0`
- `WaqfDPL-Mahfudh 1.0`
- `WaqfDPL-Khayri-Mahfudh 1.0`
- `WaqfDPL-Muqayyad 1.0`

For Muqayyad, the owner must have filled in the base level and custom
condition. If it is incomplete, stop and ask the owner.

### Categories

`quran`, `hadith`, `fiqh`, `education`, `library`, `audio`, `video`,
`publishing`, `tools`, `research`, `other`

### Languages

`ar`, `en`, `ur`, `id`, `ms`, `tr`, `fr`, `bn`, `fa`, `ha`, `sw`, `so`

### Tags

`quran`, `tafsir`, `hadith`, `fiqh`, `books`, `audio`, `video`, `education`,
`library`, `tools`, `research`, `publishing`, `translation`, `accessibility`,
`open-source`, `data`

## Step 7: Ask the owner

Before submitting, ask the owner for anything missing or uncertain:

- the private submitter name and email,
- confirmation of the current license and exact Waqf-DPL level, or approval to
  adopt the recommended Waqf-DPL level,
- a public direct link to the license evidence,
- confirmation of the public project URL and repository URL,
- which category, languages, and tags fit best,
- explicit permission to submit the completed entry for review,
- for agent API-key submission, confirmation that the owner expects a 6-digit
  verification code (OTP) by email and will share it with you promptly.

Show the owner the exact values you plan to submit and wait for confirmation.
When the agent environment provides an interactive question or single-choice
tool, use it for missing facts, OTP confirmation, and final approval; otherwise
ask in plain text. Never infer an answer.

Do not set `ownershipConfirmed` to `true` until the owner or authorized
maintainer has explicitly confirmed permission. If the owner is unavailable,
stop; do not submit a real project with placeholder contact details.

To claim or correct an existing directory entry, use the claim link on its
detail page or email salam@waqftech.org. A WaqfTech reviewer verifies the
request and replaces the contact details through the protected admin flow.

## Step 8: Submit

### Agent API-key path (preferred for agents)

Ask the owner for their name, verified email, and explicit permission before
starting the handshake. Prepare the project payload first so the flow is quick.

Before requesting the handshake, tell the owner clearly that they will receive
a 6-digit one-time verification code (OTP) by email at the address they provide,
that it expires in 10 minutes, and that they must share it with you promptly so
you can finish the submission. Confirm they expect the email and agree before
you request it.

1. Request an owner verification code (does not create an entry):

```http
POST https://waqftech.org/api/directory/handshake
Content-Type: application/json

{ "submitterName": "Owner Name", "submitterEmail": "owner@example.org", "projectName": "Example project" }
```

Response `201`: `{ "ok": true, "handshakeId": "...", "expiresAt": "...", "requestId": "..." }`.
A 6-digit code is emailed to the owner and expires in 10 minutes. The owner
must give the code to the agent. A resend within 60 seconds is rate-limited.

2. Exchange the owner's code for a one-time submission key:

```http
POST https://waqftech.org/api/directory/handshake/<handshakeId>/exchange
Content-Type: application/json

{ "code": "123456" }
```

Response `200` gives `apiKey` (prefix `wdk_`, scope `directory:submit`) and
`expiresAt` one hour later. The key is stored hashed and can create only one
pending entry. Never log or reuse it after submission.

3. Submit the pending entry with the key in the Authorization header:

```http
POST https://waqftech.org/api/directory/submissions
Authorization: Bearer <apiKey>
Idempotency-Key: <8..128 chars from [A-Za-z0-9_-]>
Content-Type: application/json
```

Use the same JSON payload below, but omit `turnstileToken`. Keep
`ownershipConfirmed: true`, and make `submitterEmail` exactly match the owner
email verified by the handshake. A lost response can be retried once with the
same `Idempotency-Key`; otherwise an expired or used key returns `401` and needs
a new handshake. A wrong code returns `401`; five wrong tries retire the code.

### Browser or direct Turnstile path

For a human-managed browser submission, open the live form:

- Arabic: https://waqftech.org/directory/submit
- English: https://waqftech.org/en/directory/submit

The form uses Turnstile with action `directory`. If you are a browser agent,
fill every field, show the owner the values, ask the owner to complete the
Turnstile check and press submit, and stop after the success message appears.

Direct API without an API key is still possible only if a real, unexpired
Turnstile token from the same live form session is available:

```http
POST https://waqftech.org/api/directory/submissions
Content-Type: application/json
Idempotency-Key: <8..128 chars from [A-Za-z0-9_-]>
```

```json
{
  "name": "Example project",
  "url": "https://example.org",
  "repoUrl": "https://github.com/example/project",
  "descriptionAr": "وصف عربي واضح ومختصر.",
  "descriptionEn": "A clear short description.",
  "category": "tools",
  "licenseLevel": "WaqfDPL-Isnad 1.0",
  "licenseEvidenceUrl": "https://github.com/example/project/blob/main/LICENSE.md",
  "languages": ["ar", "en"],
  "tags": ["tools", "open-source"],
  "story": {
    "whyBuilt": "لماذا بُني هذا المشروع؟",
    "problem": "الحاجة والمشكلة",
    "statusQuo": "تحدي الواقع القائم",
    "engineeringAnswer": "الجواب الهندسي",
    "architecture": "الحل التقني والمعماري",
    "features": ["المواصفة الأولى", "المواصفة الثانية"]
  },
  "submitterName": "Owner Name",
  "submitterEmail": "owner@example.org",
  "ownershipConfirmed": true,
  "company": "",
  "turnstileToken": "<real token from the live form>"
}
```

Use one fresh `Idempotency-Key` per submission attempt. Reusing the same key
for a retry returns the existing row instead of creating a second one.

## Step 9: Report the result

- `201` with `{ "ok": true, "id": "..." }`: saved as pending review. Tell the
  owner it is awaiting manual review and give them the submission id.
- `200` with `"duplicate": true`: already received; do not submit again.
- `409 CONFLICT`: already listed; stop and tell the owner.
- `422 VALIDATION_FAILED`: correct the fields listed in `error.fields` and ask
  the owner before retrying.
- `401 UNAUTHORIZED`: the code is invalid, expired, or exhausted, or the API
  key is invalid, expired, or already used. Request a new handshake after asking
  the owner again.
- `403 TURNSTILE_FAILED`: ask the owner to complete the challenge and retry once.
- `429 RATE_LIMITED`: wait and retry later; do not hammer the endpoint.
- `503 SERVICE_UNAVAILABLE` or `500 INTERNAL_ERROR`: keep the prepared values
  and tell the owner to retry later.

Never tell the owner the project is published. Reviewers approve, reject, or
archive entries through the WaqfTech admin flow.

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
- Single Agent Guide: this file is the canonical full-cycle guide served at
  https://waqftech.org/license/AGENTS.md; `/directory/AGENTS.md` redirects to it.
  Keep the directory field, endpoint, and handshake details in sync with
  waqftech.org.
- RTL Markdown Tables: Wrap Arabic Markdown tables in `<div dir="rtl">` (with a
  blank line after `<div dir="rtl">`) and use `---:` column separators so GitHub
  renders columns right-to-left.
