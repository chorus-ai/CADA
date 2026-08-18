# Other Modules

A few annotation modules exist for more specialized data types. They're less commonly
used than the core modules, but follow the same viewer-plus-form pattern described in
[Annotation Modules](annotation-modules.md).

## DICOM Imaging

Navigate studies and series in a medical image viewer, then apply classification labels
frame by frame. Unlike most modules, you can add new labels on the fly rather than
being limited to a fixed set defined up front.

## Diet

Review dietary intake and nutrition events. Hovering over any food token shows a rich
tooltip explaining it, so you don't need outside reference material to annotate
accurately.

## Multimodal Cohorts (COT)

"COT" stands for co-occurring tokens — this module is built for reviewing syndromes
that are defined by a combination of signals rather than any single one, for example
**Sepsis** or **ARDS**. Labs, vital signs, ventilation data, and demographics from the
window of time before onset are combined and reviewed together, rather than one data
type at a time.
