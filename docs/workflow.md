# Workflow

Every CADA project moves through the same four stages, from raw cohort data to a
gold-standard, adjudicated result.

```
Cohort  →  Assign  →  Annotate  →  Adjudicate
```

### 1. Cohort

An admin creates a project, attaches the form that defines what questions annotators
will answer, and loads the project's files and events (from the data bucket).

### 2. Assign

The admin adds users to the project, giving each one a project-level role —
**annotator** or **adjudicator** — and distributes events across the annotators.
Specific records/files can also be assigned to specific annotators. See
[Roles & Permissions](roles-and-permissions.md) for who is allowed to hold which role,
and why annotator and adjudicator can't be the same person on the same project.

### 3. Annotate

Each annotator works through their own assigned events, one at a time, in whichever
annotation module the project uses (waveform viewer, text viewer, entity tagger, rating
form, image viewer, …). Annotators work independently — they can't see anyone else's
answers. See [Annotation Modules](annotation-modules.md) for what each module looks
like.

### 4. Adjudicate

Once an event has been labeled by its annotators, an adjudicator opens it, sees every
annotator's answer side by side along with their agreement, and picks the single final
value. That value becomes the event's gold-standard result, ready for reporting and
export. See [Adjudication](adjudication.md) for details.

## Where each role sits in this flow

| Stage | Who |
|---|---|
| Cohort, Assign | Admin |
| Annotate | Annotator |
| Adjudicate | Adjudicator |

Everyone's entry point into this flow is the [Dashboard](dashboard.md), which shows
your assignments grouped by role.
