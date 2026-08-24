# Changelog - Inkpack 40K - Necrons (Mechanoids)

## Unreleased
- Optional custom event (exposed tomb salvage drop) with an XML
  Extensions disable checkbox (default on). No extra clusters.
- Expanded dynasty / tomb-world / lord name banks and fixed the
  faction namer to use `r_name` (the old `factionName` root never
  resolved, so generated names could fail or repeat).
- Servitor / servo-skull designations no longer use Magos or Adept as
  prefixes (those are titles, not machine names).

## 1.0.0 (first Workshop release)
- Mechanoids converted to Necrons: pawns, factions, events, quests,
  mechanitor terminology, and flavor text.
- Canonical unit mapping fixed pre-1.0: every mech now has a unique Necron
  label (e.g. Warqueen = necron phaeron, Diabolus = necron lokhust lord,
  Blaster/Gunner Centipedes split into gauss/tesla immortals).
- Necron green recolors for all mech pawn kinds, including Odyssey and
  Vanilla Gravship Expanded mechs when present.
- Players can no longer gestate Necron combat units (lore: Necrons are an
  ancient race, not colony constructs). Worker mechs are Mechanicus
  servitors and remain fully craftable; the excavator servitor (Tunneler)
  keeps its vanilla research gate.
- Optional in-game toggles via XML Extensions (soft dependency; the mod
  works without it, restart required to apply): disable the Necron
  recolors, or restore vanilla gestation of combat mechs.
- Zero patch errors loading solo (Core, Biotech optional) or with the full
  mod stack.
