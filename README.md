# Regnum Combat

Precision melee and spell-disruption systems for the Regnum SMP.

Repository: [iankengott/regnum-combat](https://github.com/iankengott/regnum-combat)
Main-PC checkout: `/home/iank/Desktop/my mods/mods-editing/regnum-combat`

## Owns

- Timing- and technique-driven combo chains.
- Stances, parries, charged attacks, interrupts, and advanced melee techniques.
- Weapon/enchantment requirements and skill windows for reverse-unwriting spells.
- PvP-safe combat toggles and server-authoritative combat validation.

## Boundary

[Vector-Regnum](https://github.com/iankengott/vector-regnum) owns active spell
traces, disruption permissions, and the bounded reverse-execution API. This
repository decides whether a melee action legitimately requests disruption; it
does not mutate another mod's VM state directly.

## Status

Repository scaffold only. Target platform: NeoForge 1.21.1. First prototype is
one combo and one permission-checked reverse-unwriting interaction.
Precision melee and spell-disruption systems for the Regnum SMP
