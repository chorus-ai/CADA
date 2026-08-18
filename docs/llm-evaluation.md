# LLM Output Evaluation

A rating workspace for scoring model-generated answers, used to build evaluation datasets for clinical LLMs.

![LLM output evaluation](../.gitbook/assets/06-llm-eval.png)

## How it works

For each model-generated answer, you rate it across several axes using rating scales, typically including:

* **Detection** — did the model correctly identify what it was asked to identify?
* **Factual accuracy** — is the answer factually correct against the source data?
* **Completeness** — does the answer cover everything it should?
* **Logic** — is the answer's reasoning sound?
* **Encounter grounding** — is the answer properly grounded in the right patient encounter?

Each event you rate becomes a labeled example in the project's evaluation dataset, used to measure and improve the underlying model. As with the other modules, your ratings feed into [Adjudication](adjudication.md) when a project has multiple raters per answer.
