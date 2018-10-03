## Installing ff4fepr

From a POSIX python environment:
```
git clone https://github.com/goladus/ff4fepr.git
cd ff4fepr
python setup.py sdist
pip install --upgrade dist/ff4fepr-0.0.1.tar.gz
```

Ff4fepr is not yet supported on windows except via [cygwin](http://www.cygwin.com).

## Using ff4fepr

You can use `ff4fe-post-randomizer -h` to get a list of options.  Details about options can be found in the [Options Documentation](https://github.com/goladus/ff4fepr/wiki/Options-Documentation) on the wiki.  The basic format is:

```
ff4fe-post-randomizer [-s<seed-string>] [<various options and flags>] [-v] --apply /path/to/FreeEnterprise-seed.smc 
```

Given there are a great many options and the command lines can get very long, a script can be helpful.

### Creating a randomizer script (optional).

Create a file named `randomization-set-1.sh` and add:
```
#!/bin/bash
ff4fe-post-randomizer \
    --rydia-allrares \
    --dual-wield Edward \
    --restore-j-drops \
    --remove-bossbit "Venom*,Dispel*" \
    --randomize-learned rydia-black,palom-black,porom-white,rosa-white \
    --ct-rebalance \
    --dk-equip \
    --coral-sword \
    $@
```
Make the file executable:
```
chmod 755 randomization-set-1.sh
```

Then, you can create seeds using that script:

```
$ for seed in MYSEED{1,2,3,4,5} 
> do 
>     ./randomization-set-1.sh fepr-test.smc -s${seed} -v -a | tail -3 
> done
0x7984a 0xda (218) -> 0x5a (90)
writing to file: fepr-test-prMYSEED1.smc
Wrote fepr-test-prMYSEED1.smc
0x7984a 0xda (218) -> 0x5a (90)
writing to file: fepr-test-prMYSEED2.smc
Wrote fepr-test-prMYSEED2.smc
0x7984a 0xda (218) -> 0x5a (90)
writing to file: fepr-test-prMYSEED3.smc
Wrote fepr-test-prMYSEED3.smc
0x7984a 0xda (218) -> 0x5a (90)
writing to file: fepr-test-prMYSEED4.smc
Wrote fepr-test-prMYSEED4.smc
0x7984a 0xda (218) -> 0x5a (90)
writing to file: fepr-test-prMYSEED5.smc
Wrote fepr-test-prMYSEED5.smc
```

You can look at some of the randomizations using the tool itself.

```
$ ff4fe-post-randomizer fepr-test-prMYSEED3.smc --dump-learned | head -20
- cecil-paladin:
  - [3, Sight*]
  - [8, Peep*]
  - [15, Cure2*]
  - [19, Exit*]
  - [24, Heal*]
- unknown-unknown: []
- rydia-white:
  - [3, Cure1*]
  - [4, Sight*]
  - [7, Hold*]
- rydia-black:
  - [2, Ice-1*]
  - [2, Lit-1*]
  - [5, Stop*]
  - [9, Venom*]
  - [18, Piggy*]
  - [22, Weak*]
  - [26, Toad*]
  - [34, Sleep*]
``` 
