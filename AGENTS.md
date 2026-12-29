# Working on Tecil

## Third-party code and licensing

- For research, consult only the relevant section of [reference projects](docs/references.md).
  Prefer public documentation and observable behaviour. Record requirements
  and acceptance tests in your own words, using synthetic examples.
- Implement from Tecil's specifications in a fresh session if research involved
  reading reference source. Keep external implementations out of that session.
- Do not copy, translate, port or closely reproduce third-party code, tests
  or assets without maintainer approval and verified permission.
- Before adding a dependency, check its licence and distribution obligations
  against potential proprietary and commercial releases. Flag uncertainty
  for maintainer review before proceeding with the affected work.

## Workflow

Keep each session focused on one reviewable change. Use one agent by default.
Start with the task, its acceptance criteria and the relevant files. Follow
references as needed instead of scanning the entire repository.

- Consult [vision](docs/vision.md) for product decisions, [architecture](docs/architecture.md)
  for boundaries and [roadmap](docs/roadmap.md) for sequencing.
- Treat proposed technologies as candidates until the prototype validates them.
- Preserve offline writing and existing project data. Never send manuscript
  content to external services during development. Use synthetic fixtures.
- Keep unrelated refactors, dependencies and formatting out of the diff.
- Run the smallest relevant checks first. For documentation, verify relative
  links and inspect the diff.
- In the PR, explain the change, checks performed and remaining uncertainties.
  Leave merging to the maintainer unless explicitly asked.

## Verification

Follow the [setup instructions](README.md) first. From the repository root run
`npm run check` for Svelte and strict TypeScript checks or `npm run build` to
also compile the frontend.

From `src-tauri/`, run `cargo fmt --check` and `cargo check --locked`.
Use `cargo clippy --locked -- -D warnings` for linting.

For a desktop smoke test, run `npm run tauri dev` from the root and confirm
the window displays “Tecil”. Record which platforms were actually tested.
