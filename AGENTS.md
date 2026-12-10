# AGENTS.md

## What this is
The **public** GitHub profile repository: `README.md` is the profile page, generated from `README.template.md` and a live
career API by a script and a scheduled workflow.

## Layout
- `README.template.md`: the source to edit. Values between `<!-- api:NAME -->` and `<!-- /api:NAME -->` are filled in.
- `README.md`: generated output. `bin/generate.mjs`: the generator (no dependencies).
- `.github/workflows/refresh.yml`: runs weekly, on manual or `repository_dispatch` triggers, and on pushes that change the
  template, generator or workflow. It commits `README.md` and pushes.
- `CONTRIBUTING.md`: what is generated and what is hand-written, and why.

## Checks (not run when writing this file)
- `node bin/generate.mjs --check`: fails if `README.md` is stale, writes nothing. Needs network (the API); the workflow uses
  Node 22.
- `node bin/generate.mjs`: rewrites `README.md`.
- There are no tests.

## Conventions
- Edit `README.template.md` (or `bin/generate.mjs`), not `README.md`, then regenerate. Direct README edits are overwritten.
- Role, tagline, project count, degrees and certification count come from the API: change them there, not here.
- Languages to lead with, architectures, featured projects and badges are hand-written on purpose; do not generate them.
- The generator must keep failing when the API returns an empty entity.
- A new `api:` block needs markers in the template and an entry in the generator's `blocks`.
- English; short subjects, as in `profile: ...`. Commit and push only when asked, with the configured git identity and no
  `Co-Authored-By` or other trailers.

## Do not
- Everything here is published: add no personal data beyond what the owner already chose to show, and no local paths,
  private project names, private facts or secrets.
- Do not push without being asked: a push that touches the template, generator or workflow (the filter names no branch)
  triggers a run that commits and pushes by itself.
- Do not trigger the workflow or send `repository_dispatch` unless asked; it writes to the repository.
- Do not invent claims, figures or project descriptions; take them from the API or the project itself.
- Do not widen the workflow's `contents: write` permission or change its commit identity without being asked.
