# Guardian's Crusade — QoL Merge

**Patch by Val** · Revival Project by Val

An unofficial, free quality-of-life patch for **Guardian's Crusade (USA,
SLUS-00811)** for PlayStation. The patch is distributed as an xdelta file
only: no game data is included, and you need your own copy of the game BIN.

## Download

Get the latest patch zip from the
[Releases](../../releases) page, then follow the steps below. The zip
contains the `.xdelta` patch, a `.cue` sheet, and a readme.

## Features (V1.8)

- **"Patch By Val" title credit** on the title screen, styled to match
  the game logo (new in V1.8)

- **Baby affection HUD** in the bottom-right corner, plus a Transform
  Normal/Always toggle
- **World map and minimap**: transparent gold view cone and all place names
  shown on both map states
- **Living Toy glow**: a small, soft golden glow over hidden search spots,
  NPC givers, and chests that contain a Living Toy; it disappears once the
  toy is collected or the chest is opened
- **Living Toys menu categories**: Attack / Defense / Support / Debuff /
  Utility
- **All-enemy debuffs**: debuff Living Toys can target every enemy,
  Verseus included
- **Fast travel** to inns you have unlocked
- **Skip logos** on boot
- **Movement speed x2**
- **Item stacking**
- **Chest toast** showing collected chests per area (for example
  "Chest 1/5")
- **Nehani buff**: more noticeable proc chance and stronger heal/slap

## Requirements

- Guardian's Crusade (USA) **SLUS-00811**, BIN file
- Size: **437,436,720 bytes**
- SHA-256 (stock):
  `532447af087cdbe29bca95a2e6987171cac7e06b8dbd4a7aa5b5a09a0ad752b6`

## How to apply

With [xdelta3](https://github.com/jmacd/xdelta) installed:

```sh
xdelta3 -d -s "Guardian's Crusade (USA).bin" GuardiansCrusade_QoL_Merge_V1_8.xdelta GuardiansCrusade_SLUS00811_MergeQoL_V1_8.BIN
```

The patched BIN should be 437,436,720 bytes with SHA-256:

```
4cda391645461e5ce3e8927b4d973ebd73bfa1c1de1e838af9583421e5ae2f35
```

Put the patched BIN in the same folder as
`GuardiansCrusade_SLUS00811_MergeQoL_V1_8.cue` from the release zip, then
open the `.cue` file in your emulator.

Back up your saves first, and do not overwrite your only save until you
have played a while and are sure everything works on your setup.

## Disclaimer

This is an unofficial fan-made patch, provided free of charge. It is not
affiliated with or endorsed by the original publisher or developer. You
must supply your own legally obtained copy of the game; no copyrighted
game data is distributed here.

---

## Ringkasan (Bahasa Indonesia)

Patch QoL tidak resmi dan gratis dari **Patch by Val** untuk Guardian's
Crusade (USA, SLUS-00811). Patch dibagikan sebagai file xdelta saja dari
halaman [Releases](../../releases); tidak ada data game di dalamnya, jadi
kamu perlu BIN game sendiri (437.436.720 byte, SHA-256 stock
`532447af087cdbe29bca95a2e6987171cac7e06b8dbd4a7aa5b5a09a0ad752b6`).

Baru di V1.8: kredit "Patch By Val" di title screen, gayanya disamakan
dengan logo game.

Isi QoL V1.8: HUD affection Baby + toggle Transform Normal/Always, cone
emas transparan dan nama tempat di world map/minimap, glow emas Living
Toy, menu Living Toys berkategori (Attack/Defense/Support/Debuff/Utility),
debuff ke semua musuh termasuk Verseus, fast travel ke inn yang sudah
terbuka, skip logo, kecepatan gerak x2, item stacking, toast chest per
area, dan buff Nehani.

Cara apply pakai xdelta3 seperti perintah di atas; hasil BIN-nya
ber-SHA-256
`4cda391645461e5ce3e8927b4d973ebd73bfa1c1de1e838af9583421e5ae2f35`.
Taruh satu folder dengan file `.cue` dari zip rilis, lalu buka `.cue`-nya
di emulator. Cadangkan save dulu dan jangan timpa satu-satunya save
sebelum yakin semuanya jalan.
