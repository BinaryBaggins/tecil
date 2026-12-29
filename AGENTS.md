# Working on Tecil

Keep each session focused on one reviewable change. Use one agent by default.
Start with the task, its acceptance criteria and the relevant files. Follow
references as needed instead of scanning the entire repository.

- Consult [vision](docs/vision.md) for product decisions, [architecture](docs/architecture.md)
  for boundaries and [roadmap](docs/roadmap.md) for sequencing.
- For design comparisons, read only the relevant section of [reference projects](docs/references.md).
  Skip external research unless the task depends on it.
- Treat proposed technologies as candidates until the prototype validates them.
- Preserve offline writing and existing project data. Never send manuscript
  content to external services during development. Use synthetic fixtures.
- Keep unrelated refactors, dependencies and formatting out of the diff.
- Run the smallest relevant checks first. For documentation, verify relative
  links and inspect the diff. No application build or test commands exist yet.
- In the PR, explain the change, checks performed and remaining uncertainties.
  Leave merging to the maintainer unless explicitly asked.

Update these instructions when the first runnable build lands.
