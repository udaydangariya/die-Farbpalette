# Triage labels

Each triage role maps to one label on GitHub. Apply the label with `gh issue edit <number> --add-label <label>`.

| Role | Label | Meaning |
|---|---|---|
| Needs evaluation | `needs-triage` | A maintainer has not yet decided what to do with the issue. |
| Waiting on reporter | `needs-info` | More information is needed from whoever reported the issue. |
| Ready for an agent | `ready-for-agent` | Fully specified; an agent can pick it up unattended. |
| Ready for a human | `ready-for-human` | Needs a person to implement it. |
| Will not action | `wontfix` | The issue will not be worked on. |

`wontfix` is one of GitHub's default labels. The other four were created for this repository.
