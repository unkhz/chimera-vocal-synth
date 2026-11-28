# Arkku in this project

Give each agent workspace a distinct friendly name, such as Gizmo or Scout.
Put the official tool name in `--harness`. Several agents can use Codex while
each has its own workspace. For example:

```sh
arkku workspace create --agent-name Gizmo --harness Codex
arkku workspace create --agent-name Scout --harness Codex
```

The default workspace names are `gizmo` and `scout`. Keep the assigned name when
resuming an existing workspace. Use `arkku workspace check` to confirm the
identity before working. Write the
`Agent`, `Models`, and `Records` trailers in each agent-authored commit.
`arkku init` provides a `.gitmessage` example.

Run `arkku guide` for the concepts, template API, examples, and editing rules that
match the installed runtime. Run `arkku --help` for command syntax.

`arkku init` ignores `.arkku/workspaces/` and `.arkku/configs/` in Git. Configs
are local project policy; workspaces contain independent clones. Run
`arkku workspace check <name>` before working and complete the printed agent
permission and working-directory checks. Keep work within your own workspace.
The check is read-only: if it reports an old location, review
`arkku workspace relocate <name> --dry-run`, stop other work in that workspace,
then run it with `--confirm` to move the existing checkout intact.

- `templates/<kind>.ts` defines each project-owned record kind: stored fields,
  filename, Markdown creation, live meta derivation, and validation.
- Records live at the paths chosen by those modules, not necessarily here.
  Read a record and its live meta with `arkku record read <kind>:<slug> --json`.
- `sequences/` is created as records are allocated. Keep its counters, the kind
  modules, this README, and the records in version control.

Follow the project's working instructions for when to create records, what states
mean, and what counts as complete. Arkku does not choose that workflow.
Before adding a kind, inspect existing modules and use `arkku template schema <kind>`
to understand their fields. If a new kind is needed, use `arkku template create <kind>`
and adapt its module before creating records.

Edit Markdown prose directly; use `arkku meta set` / `arkku meta unset` for stored
fields. Re-read a record with `arkku record read` after editing its Markdown to run
validation and see fresh meta. Preserve `id`, `kind`, and `slug`; edit the leading
`# Heading` to change the title. Derived fields are read-only, not extra frontmatter.

After changing filename rules or adding an explicit reconciliation hook, use
`arkku record reconcile <file|ref> --dry-run` to review the proposed paths and bodies,
then omit `--dry-run` to apply. It never recreates records from pristine templates.

Template modules are executable project code, including during reads and schema
inspection. Review unfamiliar modules and their imports before running them.

This file belongs to the project. Adapt it with project-specific guidance as
needed; subsequent `arkku init` calls will not overwrite it or other instructions.
