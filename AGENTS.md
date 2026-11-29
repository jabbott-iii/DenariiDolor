# AGENTS.md — Denarii Dolor

Read [CLAUDE.md](CLAUDE.md) in full before starting any task. It is the project guide for both Claude and Codex.

## Working in Codex

`CLAUDE.md`, the rules in `.claude/rules/`, and the skills were written for Claude Code, which loads some of them by
itself. Codex reads this file and lists the skills in `.agents/skills/`, but loads nothing else from the repository on
its own, so:

- **Names:** where `CLAUDE.md`, a rule, or a skill says Claude or Claude Code, it means you.
- **Rules:** read them as "Read before working" in `CLAUDE.md` says: every rule with no `paths` front matter at the
  start of each task, and each rule whose `paths` match a file before you work on that file.
- **Skills:** `.agents/skills/` holds the same `SKILL.md` files as `.claude/skills/`. Where `CLAUDE.md` shows
  `/next-task M1.1`, the Codex form is `$next-task M1.1`. In a skill, `$ARGUMENTS` stands for the text the user typed
  after the skill's name, and it is empty when they typed nothing more.
- **Skills only the maintainer starts:** the ten that `CLAUDE.md` names each have an `agents/openai.yaml` that sets
  `allow_implicit_invocation: false`, so Codex never starts one on its own.
- **The sandbox:** Codex's `workspace-write` sandbox lets commands write only in the repository and the temporary
  folders, keeps `.agents/`, `.codex/`, and `.git/` read-only, and blocks all network access, even to `127.0.0.1`.
  Under it, as of 2026-11-29 with Codex 0.172.0:
  - The Rust checks pass, once the pinned toolchain is installed and the crates that `rust/Cargo.lock` names are
    downloaded.
  - The Flutter checks fail, because Flutter writes its own cache in `~/flutter/bin/cache`, and `flutter test` (which
    `tool/coverage.sh` runs) also opens a local socket.
  - Editing a skill's copy in `.agents/skills/` needs approval to write outside the sandbox.

  When a check can't run in the sandbox, ask the maintainer to approve running it outside, and never skip it or report
  it as passed. To run the Flutter checks inside the sandbox instead, the maintainer can add the Flutter folder's
  absolute path to `sandbox_workspace_write.writable_roots` and set `sandbox_workspace_write.network_access = true` in
  `~/.codex/config.toml`.
