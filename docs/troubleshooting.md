[Prowler Overhaul](../README.md) / [Wiki](README.md) / Troubleshooting and known issues

<details>
<summary><b>All wiki pages</b></summary>

- **Getting started:** [Installation](installation.md) · [Settings](settings.md) · [Controls](controls.md)
- **Playing a Prowler:** [Protection](protection.md) · [One Paw Excavator](one-paw-excavator.md) · [Bombing](bombing.md) · [Beast](beast.md) · [Healing](healing.md) · [Fury](fury.md) · [Support Gauge](support-gauge.md) · [SP mode](sp-mode.md) · [Move damage](move-damage.md)
- **Palicos and gear:** [Skill slots and lessons](skill-slots.md) · [Mastery](mastery.md) · [Upgrade Equipment](upgrade-equipment.md) · [Honed weapons](honed-weapons.md)
- **Help and more:** [Playing online](online.md) · **Troubleshooting and known issues** · [Reporting bugs and feedback](reporting-bugs.md) · [What's planned](roadmap.md) · [Credits](credits.md)

</details>

# <img src="../media/icons/question.png" height="44" align="absmiddle" alt="">Troubleshooting and known issues

## Fixes for common problems

**The mod doesn't show up at all.**
Update your recomp: the mod needs Forge 2.0.0, which is built into current versions. Then check that the folder is `mods\prowler-overhaul\romfs`, without a second `prowler-overhaul` folder in between.

**There's no Prowler Rework page in Mod Options.**
That page needs [Purple-lib](https://gamebanana.com/mods/740376).

**Mastery is greyed out and says "Mod files missing".**
Part of the mod wasn't copied. Delete the folder and copy the whole thing again.

**Mastery is greyed out.**
It unlocks at G Rank. [Mastery before G Rank](settings.md) opens it earlier. It's also locked during a lesson, and when no training slot is free.

**Protection, Bombing, Beast or Healing still has its old moves.**
Check the [moveset toggles](settings.md#protection-toggles). If they're on, the `partial` folder inside `romfs\nativeNX` is probably missing: copy the whole mod folder again.

**<img src="../media/icons/btn_a.png" height="24" align="absmiddle" alt="A"> menu looks wrong, or Palico weapon stats don't match.**
Another mod may change the same menu or the same weapons. Mods that replace the Palico info menu, or the Smithy and Trader shop windows, can clash with this one. Load Prowler Overhaul last, or try without the other mod.

**I use Definitive Edition, or another mod with Palico weapons of its own.**
Update to alpha 0.0.9 or later: before that, honed weapons used the same slots as those mods. Playing with both hasn't been tested yet, so tell us how it goes.

**<img src="../media/icons/btn_a.png" height="24" align="absmiddle" alt="A"> message says two mods use the same place.**
Another mod uses the same place for Palico weapons, armor, skills or support moves as this one. Your honed weapons are kept safe, but show as their normal version until it's solved. Send us `log.txt`, it names the mod if we know it.

**I can only forge the first Deviant piece.**
That's on purpose, the rest are [upgrades](upgrade-equipment.md#deviant-gear). You can turn it off.

**A Palico lost a skill after I played without the mod.**
See [what happens to your save](installation.md#what-happens-to-your-save).

**The game loads forever or crashes.**
You can't press the bug report button there, but `log.txt` in the game folder still helps. [Send it](reporting-bugs.md), and say which other mods you use.

## Known issues

- Not tested together with Definitive Edition yet.
- Beast and Healing still look like before when they get hit, use items or use support moves.
- Beast also looks like before when it walks off ledges.
- The guild card's Palico page still shows an 8-pip meter.
- Skills 9 to 12 also work when that Palico is a hunting buddy.
- The mod's texts are in English in every game language.
- In Mastery, cancelling the shop list goes back to the categories, not to the lesson slot.
- A Mastery training that's still running when you remove the mod stays in the Dojo, so the vanilla game may finish it. Let trainings finish first.
- Bomb blast damage and some upgrade costs have had little testing.

---

[← Playing online](online.md) · [Wiki](README.md) · [Reporting bugs and feedback →](reporting-bugs.md)
