Incomplete options documentation.  Priority is on the options that are less self-explanatory.

### Add Spells to Weapons
option: `--add-spells-to-weapons <argument string>`

This option adds spells to weapons, which can be casted by using them in the same way you use the Flame Spear or the Stardust Rod in the original game.  The format of the argument string is a comma-delimited list of Weapon/Spell combinations.  Each weapon/spell combination uses the following format:  `<WeaponName>=<SpellName>:<VisualName>:<SpellPower>`.

The `<WeaponName>` must be a string that corresponds to a weapon name in the [item list](https://github.com/goladus/ff4fepr/blob/master/ff4fepr/resources/items.yml).  This is true even if the in-game text for the weapon has been changed.  If the string includes spaces, quotation marks must be used(see examples).  `<SpellName>` and `<VisualName>` should be strings that correspond to entries in the [spells list](https://github.com/goladus/ff4fepr/blob/master/ff4fepr/resources/spells.yml).  `<SpellPower>` should be a value between `1` and `255`.

Examples:
This adds the MegaNuke effect to the Rod, using the MegaNuke visual and with a spell power of 2.  Without the `--apply` flag, a modified file will not be created, and the output will simply show which offsets will be modified.
```
$ ff4fe-post-randomizer FreeEnterprise-J2KCTSBE3X2Y2Z-FEPRTEST.smc --add-spells-to-weapons Rod=MegaNuke:MegaNuke:2
0x7913b 0x48 (72) -> 0xa6 (166)
0x79077 0x1 (1) -> 0x2 (2)
0x7d4e7 0x48 (72) -> 0xa6 (166)
```
You can see that 3 offsets are modified.  Two are changed from spell 72 to spell 166.  You can see that 72 corresponds to the Rod effect in the [spells list](https://github.com/goladus/ff4fepr/blob/master/ff4fepr/resources/spells.yml)(0-indexed list), and 166 corresponds to MegaNuke.  The Rod has SpellPower 1 by default, so we are increasing it to 2.

To use a different visual, you can pick a different spell name.  (Currently only spell names work, there may be additional visual effects but I have not indexed them at this time).  For example:

```
$ ff4fe-post-randomizer FreeEnterprise-J2KCTSBE3X2Y2Z-FEPRTEST.smc --add-spells-to-weapons Rod=MegaNuke:Tornado:2
0x7913b 0x48 (72) -> 0xa6 (166)
0x79077 0x1 (1) -> 0x2 (2)
0x7d4e7 0x48 (72) -> 0x9e (158)
```

If the item name or spell name has spaces or special characters, they must be escaped or enclosed in quotes according to the rules of your shell.  You can enclose the entire string or just the item with the space in it.

```
$ ff4fe-post-randomizer FreeEnterprise-J2KCTSBE3X2Y2Z-FEPRTEST.smc --add-spells-to-weapons "Black Sword"="Comet*":"Black Hole":8
0x791c3 0x0 (0) -> 0x40 (64)
0x79088 0x0 (0) -> 0x8 (8)
0x7d4f8 0x0 (0) -> 0x7d (125)
```
```
$ ff4fe-post-randomizer FreeEnterprise-J2KCTSBE3X2Y2Z-FEPRTEST.smc --add-spells-to-weapons "Black Sword=Comet*:Black Hole:8"
0x791c3 0x0 (0) -> 0x40 (64)
0x79088 0x0 (0) -> 0x8 (8)
0x7d4f8 0x0 (0) -> 0x7d (125)
```
This adds the 'Comet' effect to Cecil's Black Sword, and uses Zeromus's "Black Hole" spell visual.

### Enable Dual Wield
option: `--dual-wield <char1>,<char2>...`

Enables dual wield for the specified list of characters.  Valid character names for this command come from the [Character Starting Stats](https://github.com/goladus/ff4fepr/wiki/Character-Lists#starting-stats) list.

```
DKCecil
Kain
Rydia
Tellah
Edward
Rosa
Yang
Palom
Porom
PaladinCecil
Cid
Edge
FuSoYa
```
Example: Allow Edward and Cid to hold a weapon in both hands. (Note that 2-handed weapons, like Harps and Hammers, still require 2 hands to wield)
```
$ ff4fe-post-randomizer fepr-test.smc --dual-wield Edward,Cid
0x7a980 0x85 (133) -> 0xc5 (197)
0x7aa40 0x8e (142) -> 0xce (206)
```

### Replace Commandset
option: `--replace-commandset <character>:<cmd1>,<cmd2>,...<cmd5>`

This option replaces the entire commandset for the specified character.  Menu commands are specified here: [Battle Commands](https://github.com/goladus/ff4fepr/blob/master/ff4fepr/resources/battle-commands.yml)  Example:

```
$ ff4fe-post-randomizer fepr-test.smc --replace-commandset DKCecil=Fight,Dark,Dart,Item
0x9fd55 0x0 (0) -> 0x0 (0)
0x9fd56 0x5 (5) -> 0x5 (5)
0x9fd57 0x1 (1) -> 0x16 (22)
0x9fd58 0xff (255) -> 0x1 (1)
0x9fd59 0xff (255) -> 0xff (255)
```

Valid character names are from the [character joins](https://github.com/goladus/ff4fepr/wiki/Character-Lists#character-joins) list (note that I have not thoroughly tested each of these.  I suspect some slots such as BaronYang and ZotRosa are not used in Free Enterprise, but I have not tested thoroughly).

### Restore Japanese Drop (and Steal) Tables for Monsters
option: `--restore-j-drops`

This option restores the drop tables to the original items from the Japanese game.

### Set Starting Stats for Characters
option: `--set-char-stats <char stats specification>`

This option allows character starting stats to be changed.  The format is `<CharName1>:<Stat1>=<Value>,<Stat2>=<Value>.<CharName2>:<Stat1>=<Value>...`.  This is kind of ugly so I might try to improve it when I get the chance.



### Shuffle Weapon Attack Power
option: `--shuffle-weaponatk <categories>`

This option shuffles weapon attack power within the specified categories.  This option currently uses these item categories: [item-categories.yml](https://github.com/goladus/ff4fepr/blob/master/ff4fepr/resources/item-categories.yml).

For example, this command shuffles the attack power of all spears with each other.  You can see the **White Spear** (109) attack power is reduced to 66 (equivalent to **Flame Spear**), while the humble **Spear** was bumped all the way to 109.
```
$ ff4fe-post-randomizer fepr-test.smc --shuffle-weaponatk spears
0x79219 0x9 (9) -> 0x6d (109)
0x79221 0x37 (55) -> 0x5c (92)
0x79229 0x42 (66) -> 0x37 (55)
0x79231 0x4d (77) -> 0x63 (99)
0x79239 0x63 (99) -> 0x58 (88)
0x79241 0x6d (109) -> 0x42 (66)
0x79249 0x58 (88) -> 0x9 (9)
0x79251 0x5c (92) -> 0x4d (77)
```

The categories are inclusive, so if you add two categories the attack powers are all shuffled with each other.  Here's Edward's Dreamer Harp getting the 80 attack power of Edge's Ninja Star:

```
$ ff4fe-post-randomizer fepr-test.smc --shuffle-weaponatk harps,stars
0x79301 0x28 (40) -> 0x12 (18)
0x79309 0x50 (80) -> 0x28 (40)
0x79321 0x8 (8) -> 0x50 (80)
0x79329 0x12 (18) -> 0x8 (8)
```

### Vary Weapon Attack Power
option: `--vary-weaponatk SPEC`

This option randomizes weapon attack power within a specified range of the original value, for the given weapon categories.  The format is `--vary-weaponatk '<low>,<high>:<weaponcategory1>,<weaponcategory2>'`

This example adjusts the attack power of harps and stars in a range of -5 to 5.
```
$ ff4fe-post-randomizer fepr-test.smc --vary-weaponatk='-5,5:harps,stars'
0x79301 0x28 (40) -> 0x29 (41)
0x79309 0x50 (80) -> 0x4d (77)
0x79321 0x8 (8) -> 0x4 (4)
0x79329 0x12 (18) -> 0xd (13)
```
