# Kill the noise

An Agent Skill for designing business software around the way people actually run a business.

It grew out of work with CEOs and factory teams: a confusing due-date label, a proposed inventory subscription that could be replaced with a small addition to an existing system, and a financial-first order pipeline.

## Install

Copy the entire `kill-the-noise` folder into your agent's skills directory. For Codex, use `.agents/skills/kill-the-noise/` in a project or `~/.agents/skills/kill-the-noise/` for personal use. For Claude Code, use `.claude/skills/kill-the-noise/` or `~/.claude/skills/kill-the-noise/`. Other Agent Skills-compatible tools may use different locations; consult their documentation. If replacing the previous `show-me` skill, remove its old folder to avoid duplicate behavior.

## Use

- Use `$kill-the-noise` to review this CEO dashboard.
- Use `$kill-the-noise` to challenge this proposed inventory integration before we build it.
- Use `$kill-the-noise` to design the order workflow separately for management and production staff.

## Contents

- `SKILL.md`: primary instructions
- `references/`: build/buy analysis, interface review, examples
- `evals/`: repeatable behavioral evaluation prompts

The skill does not require dependencies, a network connection, or a particular technology stack. It does not promise that custom software is always cheaper or that a visually simple system is always usable. It asks for evidence and preserves essential controls.

The discovery interview takes inspiration from Matt Pocock's [grill-me](https://github.com/mattpocock/skills). Related usability principles: [Jakob Nielsen's usability heuristics](https://www.nngroup.com/articles/ten-usability-heuristics/).

This downloadable edition was reconstructed from the original discussion because the previously installed package files were not accessible. The included evaluation prompts are supplied for testing, not presented as completed evaluations.
