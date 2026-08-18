# Entity Annotation (NER)

A verification workspace for entities that were automatically extracted from clinical text by an NLP pipeline (for example MetaMap) — drugs, persons, conditions, and similar tagged spans.

![Entity annotation](../.gitbook/assets/05-entity.png)

## How it works

* Extracted entities (for example `PERSON` and `DRUG` tags) are shown inline, directly over the raw note text, rather than in a separate list.
* Your job is to verify each tag — confirm it's correct, or correct it — which is much faster than reading the note and re-finding each entity yourself.

This module exists because automated NLP extraction isn't perfect: entity annotation is the human-in-the-loop check before extracted entities are trusted as ground truth. See [Workflow](workflow.md) for how your corrections feed into a project's final, adjudicated results.
