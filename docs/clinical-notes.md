# Clinical Notes

A concept-level review workspace for real clinical notes.

![Clinical notes annotation](../.gitbook/assets/04-notes.png)

## How it works

* The note is shown with its clinically relevant concepts highlighted inline.
* Selecting a highlighted concept drives a structured question form on the right — typically asking things like whether the concept is correct, whether it's attached to the right encounter, and what its status is. Questions can be conditional, so later questions may only appear based on how you answer earlier ones.
* You step through every highlighted concept in the note, one at a time ("1 of N"), until the note is complete.

This concept-by-concept review is what feeds [Adjudication](adjudication.md) for notes projects — the adjudicator sees the same note and question layout, with every annotator's answers layered in for comparison.
