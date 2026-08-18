# Annotation Modules

Every CADA project uses one annotation module, chosen to fit its data. Whichever module
a project uses, the screen follows the same basic pattern: **a content viewer on the
left** (waveform, text, image, …) **and a form panel on the right** (the fields defined
by the project's form, with previous/next controls to step through your assigned
events).

The modules with dedicated CADA screens today:

| Module | What you annotate |
|---|---|
| [AFib Annotation](afib-annotation.md) | ECG waveform segments — AFib, normal, or noisy |
| [Signal Quality (SQi)](signal-quality.md) | Time windows across stacked physiological signal channels |
| [Clinical Notes](clinical-notes.md) | Highlighted clinical concepts inside a note |
| [Entity Annotation (NER)](entity-annotation.md) | Extracted entities (drugs, persons, conditions) tagged inline in text |
| [LLM Output Evaluation](llm-evaluation.md) | Model-generated answers, rated across multiple quality axes |
| [Other Modules](other-modules.md) | DICOM imaging, Diet, and Multimodal Cohorts (COT) |

Whichever module you're assigned to, once your labels are submitted they're picked up
in [Adjudication](adjudication.md), where multiple annotators' answers get reconciled
into one final value.
