[Prowler Overhaul](../README.md) / [Wiki](README.md) / Installation

<details>
<summary><b>All wiki pages</b></summary>

- **Getting started:** **Installation** · [Settings](settings.md) · [Controls](controls.md)
- **Playing a Prowler:** [Protection](protection.md) · [One Paw Excavator](one-paw-excavator.md) · [Bombing](bombing.md) · [Beast](beast.md) · [Healing](healing.md) · [Fury](fury.md) · [Support Gauge](support-gauge.md) · [SP mode](sp-mode.md) · [Move damage](move-damage.md)
- **Palicos and gear:** [Skill slots and lessons](skill-slots.md) · [Mastery](mastery.md) · [Upgrade Equipment](upgrade-equipment.md) · [Honed weapons](honed-weapons.md)
- **Help and more:** [Playing online](online.md) · [Troubleshooting and known issues](troubleshooting.md) · [Reporting bugs and feedback](reporting-bugs.md) · [What's planned](roadmap.md) · [Credits](credits.md)

</details>

# <img src="../media/icons/box.png" height="44" align="absmiddle" alt="">Installation

## What you need

- **MHGU 1.4.0** on an up-to-date [MHGURecomp](https://github.com/morerokk/MHGURecomp/releases). Alpha 0.0.11 was tested on 0.24.2.
- **Forge 2.0.0**, which current versions of the recomp have built in. On an older recomp the mod doesn't load.
- **[Purple-lib](https://gamebanana.com/mods/740376), highly recommended.** It adds the [Prowler Rework page](settings.md) to Mod Options. Without it you don't get the in-game guide, the settings or the bug report button. Everything else works.

## 1. Back up your save

Copy the folder `%APPDATA%\MHGURecomp\save` somewhere safe. (Paste that path into the address bar of File Explorer.) The recomp makes its own backups in `save\backups`, but do this anyway. It's an alpha.

## 2. Put the mod in place

1. Download the zip from the [latest release](../../../releases/latest) or from [GameBanana](https://gamebanana.com/mods/760433). It's the same file.
2. Unzip it.
3. Copy the **whole** `prowler-overhaul` folder, with its `romfs` folder inside, into your recomp's `mods` folder.

It should look like this:

```
mods
└── prowler-overhaul
    ├── manifest.json
    ├── README.txt
    └── romfs
```

## 3. Load order

Only if you use `mods\load_order.txt`: add a line `prowler-overhaul` **after** GU Rebalanced and other mods that change Palicos.

## 4. Check that it works

- **With Purple-lib:** Options > Mod Options has a **Prowler Rework** page.
- **Without it:** the Palico Smithy has a new **Upgrade Equipment** option.

Nothing there? See [Troubleshooting](troubleshooting.md).

## Updating

Delete the old `prowler-overhaul` folder, then copy the new one in. Your progress isn't in that folder, so it stays.

## Uninstalling

Let running [Mastery](mastery.md) trainings finish, then delete the `prowler-overhaul` folder.

## What happens to your save

**Your game save stays vanilla.** What the mod adds to your Palicos is kept in its own file, `prowler_rework.bin`, next to your save.

| | Where it's saved |
|---|---|
| Skills equipped in slots 9 to 12 | `prowler_rework.bin` |
| Lesson slots 3 and 4 | `prowler_rework.bin` |
| Mastery trainings in progress | `prowler_rework.bin` |
| What Mastery taught into lesson slots 1 and 2 | Your game save, like any lesson |
| Honed weapons | The save has the normal weapon, the mod remembers the honed tier |

- **Remove the mod** and your Palicos are vanilla again. Put it back and everything returns.
- **Keep `prowler_rework.bin`** if you might come back. Deleting it removes what the mod added to your Palicos.
- **Changed a Palico while the mod was off?** The save's version is kept, lesson slots 3 and 4 come back on top, and skills 9 to 12 are unequipped if they could clash. A notice in the village tells you which Palico lost something.
- Each of your 3 characters is tracked separately.

---

[← Wiki](README.md) · [Wiki](README.md) · [Settings →](settings.md)
