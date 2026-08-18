# Roles & Permissions

CADA has **two independent layers of role**, so read carefully — being an admin
doesn't automatically make you an annotator or adjudicator on any given project, and
being an annotator on one project says nothing about your role on another.

| Layer | Scope | Roles | Cardinality |
|---|---|---|---|
| **App-level** | The whole CADA app | `admin`, `user` | One role per person, app-wide |
| **Project-level** | A single project | `annotator`, `adjudicator` | One role per person, per project |

- Your **app-level** role controls what you see in the shell: `admin` gets the admin
  sidebar (User, Project, Bucket, Model, Report); `user` gets the Dashboard only.
- Your **project-level** role controls the job you do inside a project you've been
  added to: annotate it, or adjudicate it.
- **Only a CADA admin can assign roles.** There's no self-signup into a project — an
  admin adds you and sets your role via the User or Project screens.

## What each role can and can't do

| Role | Layer | Can do | Cannot do |
|---|---|---|---|
| **Admin / Manager** | App | Create/edit projects & forms, manage users, assign roles & files, view reports | — |
| **Annotator** | Project | Label their own assigned events | See other annotators' labels, or adjudicate |
| **Adjudicator** | Project | Review every annotator's labels for an event and set the final value | Adjudicate events they personally annotated |

### Permission matrix

| Action | Admin | Adjudicator | Annotator |
|---|:--:|:--:|:--:|
| Create / edit project & form | ✅ | ❌ | ❌ |
| Add users to a project & set their role | ✅ | ❌ | ❌ |
| Assign files/records | ✅ | ❌ | ❌ |
| Annotate their own assigned events | ✅* | ❌ | ✅ |
| See all annotators' values for an event | ✅ | ✅ | ❌ |
| Adjudicate (set the final value) | ✅* | ✅ | ❌ |
| View reports / export | ✅ | ✅ (own project) | ✅ (own work) |

\* Only if the admin has *also* assigned themselves that project role — being an admin
doesn't grant annotator/adjudicator permissions by itself.

## Holding more than one role

| Combination | Allowed? | Why |
|---|---|---|
| Admin + Annotator or Adjudicator (on some project) | ✅ | App role and project role are separate layers. |
| Annotator on Project A + Adjudicator on Project B | ✅ | Project roles are independent per project. |
| Annotator **and** Adjudicator on the **same** project | ❌ | Conflict of interest — you'd be reviewing your own work. CADA's rule is you never adjudicate events you annotated. |
| Two app-level roles at once (`admin` and `user`) | ❌ | App role is a single value; `admin` supersedes `user`. |

## How responsibility flows

```
Admin
  ├─ creates a Project, attaches a Form, loads Files/Events
  ├─ assigns a User as annotator on a Project  → that user gets event assignments
  ├─ assigns a User as adjudicator on a Project → that user reviews all annotations
  └─ assigns specific Records/Files to specific annotators

Annotator   labels their own assigned events        → becomes a completed annotation
Adjudicator compares every annotator's values        → sets the final, gold-standard value
```

See [Workflow](workflow.md) for how this plays out project by project, and
[Adjudication](adjudication.md) for what the adjudicator's screen actually looks like.
