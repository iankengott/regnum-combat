# Regnum Combat AI handoff

This file is the starting point for any AI or developer continuing this mod.
Regnum Combat targets **NeoForge 1.21.1**, but this repository is currently a
documentation scaffold only: no gameplay behavior, build, or test command is
implemented yet.

## Read first

1. Read `README.md` for the current scope, integration boundary, and confirmed
   facts. Until a numbered `ROADMAP.md` exists, the README is authoritative.
2. If a numbered `ROADMAP.md` is added, its unfinished queue becomes the
   canonical work order. Re-read it before reporting or implementing what is
   next, and never report a checked item as unfinished.
3. Run `hostname; whoami` before using a machine-specific path. The Main PC is
   `nixos`/`iank`; notes and paths written for it do not apply literally on
   another machine.

Never invent implemented features, test counts, launchers, scripts, or commands
that the scaffold does not contain.

## Current checkpoint

As of 2026-08-13, the repository has only its scope README and this handoff.
The intended first playable slice is one timing-driven combo and one
permission-checked reverse-unwriting interaction on NeoForge 1.21.1. A class or
stub alone is not a completed gameplay milestone.

## Subagent collaboration

Use only **Sol high** for focused code/test tasks and **Luna max** for
cross-cutting design, integration, or difficult review. If those profiles are
unavailable, keep the work in the parent rather than substituting another
model. Give agents bounded, non-overlapping files. The parent owns integration,
documentation, and the complete verification ladder.

## Repository and machine boundaries

- Main-PC checkout:
  `/home/iank/Desktop/my mods/mods-editing/regnum-combat`
- Public remote: `https://github.com/iankengott/regnum-combat`
- This repository has no Hermes mirror, development port, launcher, or service
  yet. Do not claim or create one without an explicit project decision.
- Never touch production/modpack servers, port 25565, tmux Minecraft sessions,
  unrelated saves, or another Regnum repository while testing this project.
- Preserve unrelated user changes and keep generated worlds, logs, build
  output, and visual evidence out of git.

## Scope and integration boundary

This mod owns combo chains, stances, parries, charged attacks, interrupts,
advanced melee techniques, their equipment/skill requirements, and PvP-safe
combat validation. Vector-Regnum owns active spell traces, disruption
permissions, and bounded reverse-execution. This mod may decide whether a melee
action legitimately requests disruption; it must use a versioned API and never
mutate Vector-Regnum's VM state directly.

## Required verification ladder

Use verification proportionate to the repository state and the change:

1. While this is a scaffold, validate documentation only:

   ```bash
   git diff --check
   ```

   Also search for stale scope, platform, path, and status claims.
2. When a Java/Gradle project exists, use Java 21 and run its documented clean
   test/build task. Validate every tracked JSON file with `jq empty` and every
   tracked shell script with `bash -n`. Do not publish example commands here
   until those files and tasks actually exist.
3. For server integration or gameplay, test on an isolated dedicated server
   and client using non-production worlds and ports. Player-visible work
   requires opening the client, directly inspecting the requested behavior,
   and recording what was seen; a screenshot file alone is not verification.

Pure documentation changes stop after step 1. Gameplay is not complete without
all applicable automated, dedicated-server/client, and visual checks.

## Regression and safety invariants

- Damage, reach, timing windows, combo state, interrupts, and disruption
  requests are server-authoritative; client packets are untrusted intent.
- Every action validates actor, target, weapon/enchantment and skill
  requirements, range, line of sight, cooldown, world state, and PvP/team rules.
- Combo and parry windows are tick-bounded and deterministic. Disconnect,
  death, dimension change, unload, restart, or invalid equipment clears or
  safely reconciles transient combat state.
- Reverse-unwriting requires Vector-Regnum's explicit permission and bounded
  API; no reflection, direct VM access, arbitrary rewind, or client-selected
  spell mutation is allowed.
- Rejected, duplicated, delayed, or replayed requests cannot grant extra hits,
  extend windows, bypass costs, or disrupt a spell twice.
- Accessibility and cosmetic settings may clarify combat telegraphs but never
  alter authoritative timing or outcomes.

## Keeping the handoff current

After a meaningful change:

- update `README.md` and, once present, the numbered `ROADMAP.md` in the same
  pass;
- update this checkpoint, real commands, test counts, and verified evidence;
- update the `Regnum Combat` project hub in the Main-PC Obsidian memory vault;
- remove stale statements that completed work still remains.

Never check off a roadmap item for a stub. It needs an end-to-end bounded path,
automated coverage, multiplayer verification, and visual confirmation whenever
it affects the game.
