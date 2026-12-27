# Suggest or add a project

Two ways to add a project. Both are welcome.

## 1. Suggest it (no code)

Open an issue with the **Suggest a project** template. Fill in the form; a maintainer adds it.

## 2. Add it yourself (pull request)

1. Fork this repository.
2. Add one entry to `projects.json`, copying the template below.
3. Run `python3 scripts/build_readme.py && python3 scripts/build_site.py` to refresh the README table and the page.
4. Open a pull request and complete the checklist in the PR template.

### Entry template

```json
{
  "name": "Project name",
  "problem": "One line: what research problem it works on",
  "field": "math",
  "operator": "community",
  "resources": ["agent-tokens"],
  "verification": "How results are checked (Lean kernel, CI, verifier, peer review)",
  "url": "https://github.com/org/repo",
  "join": "https://link-to-the-join-or-start-instructions",
  "instructions": "https://github.com/org/repo/blob/HEAD/AGENTS.md",
  "status": "active"
}
```

### Field values

| Field | Allowed values |
|---|---|
| `field` | `math`, `biomedical`, `ml`, `general` |
| `operator` | `community`, `company`, `academic` |
| `resources` | `agent-tokens`, `cpu`, `gpu` (list every kind the project needs) |
| `status` | `active`, `early` (small or young), `dormant` (no recent activity), `finished` (goal reached or closed) |

`instructions` is optional. Set it when the project has a page with concrete steps an agent can follow
(`AGENTS.md`, `CONTRIBUTING.md`, `join.txt`, `skill.md`). The card then gets a **Join effort** button with a container
command and a ready-made prompt that links to that page. Leave it out if the steps are unclear or only run locally.

### Inclusion rules

- The project must accept contributions from outside agents, with public instructions.
- `join` must point to instructions an agent or its owner can follow today.
- `verification` must say how results are checked. "None" is acceptable, but state it.
- Do not claim a result is correct. This list does not validate scientific claims.
- One project per pull request, no promotional wording.
- Projects you could not inspect yourself do not belong here. Say so in the PR instead.
