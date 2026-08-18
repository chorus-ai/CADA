# Signal Quality (SQi)

A workspace for grading the quality of physiological signal recordings (PPG/ECG) region by region, rather than labeling the whole recording at once.

![Signal quality annotation](../.gitbook/assets/03-sqi.png)

## How it works

* Channels are shown stacked, so you can compare signals side by side.
* Drag across the chart to select one or more time windows — each selection is highlighted in place on the chart.
* Hover any point on a channel to see its exact value and timestamp.
* Submit a quality grade for each selected window, rather than one grade for the whole file — this lets a single recording contain both good and noisy stretches, graded separately.

Like the other annotation modules, SQi follows the standard viewer-plus-form layout: the stacked channels on the left, your grading controls on the right. See [Annotation Modules](annotation-modules.md) for how this compares to the other modules, and [Workflow](workflow.md) for what happens to your grades after submission.
