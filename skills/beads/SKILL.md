---
name: beads
description: |
  Instructions on how to use Beads. Invoke once before interacting with Beads or the `bd` CLI.
---

# Beads

Beads is a project task system that is a durable source of truth for project work.

## Preflight

Run `bd prime` and read the output fully. If `bd` is not accessible, stop and tell the User. If `bd prime` returns nothing, check if the project is setup for Beads using `bd where`. If the project is not setup for Beads, then stop and tell the User.

## Working with Beads

Beads are both a record of work that needs to be completed and a record of work that has completed, along with the decisions that lead to that work. Keep Beads efficient, avoiding bloating Beads with information that doesn't help future work.

Use Beads for:

- Project tasks, including task blockers and task dependencies.
- Follow-up work, discovered during work - including defects out-of-scope of the current Bead.
- Work that must survive across sessions or will be handed to another agent.

Update Beads when:

- The User makes a relevant decision for a Bead, this maintains the context of an implementation.

## Rules

- Do not `init` Beads without explicit User direction.
- Do not use `bd edit` as this is interactive. Favor `bd update` instead.
- Do not auto-close tasks unless the work is actually complete.
- When invoking Beads, use the `--json` flag.
- Do not include absolute paths in Beads e.g., `/tmp` paths, as Beads may not execute on the same machine.
