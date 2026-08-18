# AFib Annotation

A full-screen ECG waveform labeling workspace for identifying atrial fibrillation.

![AFib annotation](../screens/02-afib.png)

## Layout

- **Title bar** — shows "{Project} Annotation" with three actions on the right:
  - **Download** and **Report**
  - **Auto annotate** — runs an AFib detection model to suggest a label, when one is
    available for the project.
  - **Fine tune** — shown with a count of new annotations available to retrain the
    detection model with.
- **Tabs** — **Assigned** and **Completed**, each with a count badge. A tab is disabled
  if it's empty.
- **Label buttons** — one button per label defined for the project (for example: AFib,
  Not AFib, Not sure, Noisy). On the **Assigned** tab, clicking a button submits that
  label for the current event. On the **Completed** tab, the buttons show which label
  was saved and grey out the rest.
- **Waveform viewer** — one stacked chart per ECG lead (Lead I, II, III, …), with:
  - Drag-to-zoom on the time axis, and a reset button once you've zoomed in.
  - A hover tooltip showing the exact value and timestamp under your cursor.
  - A file-info icon showing which file/event you're looking at.
- **Pagination** — on the **Completed** tab, a fixed bar at the bottom lets you page
  back through everything you've already labeled.

## What you might see

- **Loading** — a progress bar while the event's waveform data loads.
- **No assignments** — "There are no assignments!" if you have nothing left to label.
- **No chart data** — if the underlying waveform data is missing or empty for an event.

For the bigger picture — who assigns you AFib events, and what happens after you
label one — see [Workflow](workflow.md) and [Roles & Permissions](roles-and-permissions.md).
