# Issue tracker: GitHub Issues

Issues and pull requests for this repository live on GitHub at `udaydangariya/die-Farbpalette`. Use the `gh` CLI for all of them.

- Create: `gh issue create --title "..." --body "..."`
- List open issues: `gh issue list --state open`
- Filter by label: `gh issue list --label needs-triage`
- View with comments: `gh issue view <number> --comments`
- Comment: `gh issue comment <number> --body "..."`
- Add or remove a label: `gh issue edit <number> --add-label ready-for-agent` or `--remove-label needs-triage`
- Close: `gh issue close <number>`

Triage roles and their labels are in `triage-labels.md`.
