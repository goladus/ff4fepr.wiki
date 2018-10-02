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
You can see that 3 offsets are modified.  Two are changed from spell 72 to spell 166.  You can see that 72 corresponds to the Rod effect in the [spells list](https://github.com/goladus/ff4fepr/blob/master/ff4fepr/resources/spells.yml)](0-indexed list), and 166 corresponds to MegaNuke.  The Rod has SpellPower 1 by default, so we are increasing it to 2.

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
