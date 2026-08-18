---
description: CADA — Cohort Anjudication & Data Annotation
---

# Overview

[![License](https://img.shields.io/badge/license-MIT-blue.svg)](https://opensource.org/licenses/MIT)

CADA is the annotation and adjudication workspace inside the **CHoRUS Equitable AI** platform. It lets expert reviewers label clinical data — ECG waveforms, signal quality, clinical notes, extracted entities, model outputs, medical images, and more — and then reconcile multiple reviewers' labels into a single, gold-standard value.

CADA is desktop-first and organized around **projects**. Each project picks one annotation module suited to its data (waveform viewer, text viewer, entity tagger, rating form, image viewer, …), and a project's users work through their assigned items in that module until every item has an agreed final value.

### The workflow, in short

```
Cohort  →  Assign  →  Annotate  →  Adjudicate
```

1. **Cohort** — an admin creates a project, attaches a form, and loads the project's files and events.
2. **Assign** — the admin adds users to the project as annotators or adjudicators, and distributes events for review.
3. **Annotate** — annotators label their assigned events, working independently.
4. **Adjudicate** — adjudicators compare every annotator's answers for an event and pick the final, gold-standard value.

See [Workflow](docs/workflow.md) for more detail.

### Roles, in short

CADA has three roles, cleanly separated so that annotation and adjudication stay independent:

| Role                | What they do                                                                                                    |
| ------------------- | --------------------------------------------------------------------------------------------------------------- |
| **Admin / Manager** | Creates projects and forms, manages users, assigns roles and files, views reports.                              |
| **Annotator**       | Labels their assigned events. Can't see other annotators' answers.                                              |
| **Adjudicator**     | Reviews all annotators' answers for an event and sets the final value. Never adjudicates their own annotations. |

See [Roles & Permissions](docs/roles-and-permissions.md) for the full picture, including which role combinations are and aren't allowed.

### Finding your way around

* [Dashboard](docs/dashboard.md) — your landing page: assignment cards grouped by role.
* [Annotation Modules](docs/annotation-modules.md) — one page per data type you might be asked to annotate (AFib, Signal Quality, Clinical Notes, Entity/NER, LLM Output Evaluation, and others).
* [Adjudication](docs/adjudication.md) — how adjudicators resolve annotator disagreement into a final value.
* [Admin Tools](docs/admin-tools.md) — project, user, bucket, model, and report screens (admin role only).

### Access CADA

* **Launch the app:** [mgh-chorus.eastus2.cloudapp.azure.com/cada](https://mgh-chorus.eastus2.cloudapp.azure.com/cada)
* **API reference:** [mgh-chorus.eastus2.cloudapp.azure.com/docs](https://mgh-chorus.eastus2.cloudapp.azure.com/docs)

If you don't see any assignments after signing in, you haven't been added to a project yet — contact your CADA admin.
