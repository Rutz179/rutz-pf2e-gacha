# Rutz's Gacha & Loot

[Discord](https://discord.gg/bB7Ca666Bv) · [Wiki](https://github.com/Rutz179/rutz-pf2e-gacha/wiki) · [한국어](README.ko.md)

Loot and rewards for Foundry VTT, whenever you want them. A player searches the room, a fight ends, or the moment just feels right: give a chance, and a quick check opens a treasure wheel of finds — mostly food, gear and potions, now and then something special. Spin again for a few coins, then keep the find or take its value in coins. Or skip the wheel and hand out items and cash yourself.

<img src="media/EN_08.gif" alt="The treasure wheel: SPIN, and the find lands on the right" width="613">

## Features
- **Open it any time** — the 🎁 button in the Rutz toolkit gives a chance to whoever you pick. They roll a check against a level-based DC, or you give it without a roll.
- **Treasure wheel** — five tiers from common to legendary. Re-spins cost coins (scaled to level, up to 3); keep the last pull or take its value in coins.
- **Hand out loot** — one GM window (💰) to deal out items and cash, with a cash cap per level.
- **Play together or in turns** — everyone plays at once on their own screen, or one at a time while the whole table watches.
- **Gacha manager** — every option in one window; its prize list lets you exclude a find or limit how many there are.
- **Gacha log** — who drew what, and when.
- **Optional: a chance after every rest** — off by default. Turn it on in the gacha manager if your table wants a check card after each rest (PF2e Rest for the Night, D&D 5e long rest).

<img src="media/EN_14.png" alt="After a critical success: the wheel a tier up" height="290">

## Systems
- **Pathfinder 2e & Starfinder 2e** — PF2e skills and Perception against level-based DCs from GM Core; finds from PF2e equipment.
- **D&D 5e** — 5e skills against 12 + proficiency bonus; finds from the SRD items, sorted by rarity.
- **Other systems** — a dice formula you set (1d20 by default) against a fixed DC; finds from the Items in your world.

## Install
Foundry → *Add-on Modules* → *Install Module* → Manifest URL:
```
https://github.com/Rutz179/rutz-pf2e-gacha/releases/latest/download/module.json
```
Foundry VTT v13–v14 · Pathfinder 2e, Starfinder 2e, D&D 5e and other systems · English / 한국어 (follows Foundry's language)

## Quick start
1. Enable the module in your world.
2. GM: press 🎁 in the Rutz toolkit group and pick who gets a chance.
3. The player rolls the check on the chat card. On a success the wheel opens: **SPIN**, spin again if you like, then **Take**.
4. To give items and cash directly, press 💰 **Hand out loot**.

Full guide: **[Wiki](https://github.com/Rutz179/rutz-pf2e-gacha/wiki)** · Macro: `game.rutzGacha.offer(actors)`

Questions and bug reports: [Issues](https://github.com/Rutz179/rutz-pf2e-gacha/issues) or [Discord](https://discord.gg/bB7Ca666Bv).
