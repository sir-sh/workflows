# Registry pieces

The same commit pins the YAML in `workflows/` and the JSON in `pieces/`. A piece is one UTF-8 file of up to 4096 bytes at `pieces/<kind>/<id>.json`. Keep your file in source control and use a pull request to publish it. The public catalog changes after merge and the next website sync.

## Build and try

Use the Sir CLI from the new registry release or the corresponding source branch.

```sh
sir piece build integration/test-writer --provider=codex --focus=tests --title="Test writer" > test-writer.json
sir piece build widget/my-day --items=clock,attention,requests --title="My day" > my-day.json
sir piece install integration/test-writer --file=test-writer.json
sir piece submit integration/test-writer --file=test-writer.json
```

Submission prompts for review and opens a GitHub pull request. Use a configured GitHub CLI with write access or pass `--fork=YOUR-GITHUB-LOGIN` for an existing fork. You can also add the file manually and open a PR. Never put personal data, customer information, keys, private project names or instructions in the file.

## Schema 1

- Each object has exactly `schema` (1), `kind`, `id`, `title`, `version` and the fields for its kind. Use a lowercase slug of 1–40 letters, numbers or internal hyphens starting with a letter. Use 1–22 ASCII letters, numbers or spaces for the public title, starting with a letter, without trailing spaces. Increment the positive integer version for updates.
- An [integration](pieces/integration) has a `provider` of `codex`, `claude` or `opencode` and a `focus` of `general`, `tests` or `docs`. Standard IDs are reserved for the corresponding provider. Built-in specialist IDs (catalog, operations, review, schedule, triage, github, mail and calendar) are reserved. Build additional profiles with their own IDs. Native tools, authentication, process arguments, permissions and confirmation stay in Sir and the provider CLI. A new runtime requires a reviewed Sir adapter.
- A [widget preset](pieces/widget) has a nonempty `items` array of unique built-in tiles chosen from `attention`, `clock`, `comparison`, `earnings`, `requests`, `routines`, `today` and `workflows`. It shares a layout without data, screenshots or credentials.
- No executable fields, HTML, shell fragments, API URLs or private settings. Installing a piece never invokes an agent. The existing workflow review and execution rules still apply to YAML.

Use **Registry** in Sir to preview and install the pinned bytes. Reload Home, then open **Add widget** or ask an installed agent by name. Remove a piece with `sir piece remove widget/my-day` before installing a different version.
