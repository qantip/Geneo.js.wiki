## Decryptable hash
I'm looking for a way to crypt (compress) array of float values to readable string (of minimal length). I want to use them to transfer values through different channels (database, email, Copy-Paste, ...)

* [Python hashids](https://pypi.python.org/pypi/hashids/0.8.3)

## Variable arguments length
I have trouble to make a method to make Gen combination. I want to make it on Gen base with variable amount of Genes to combine. My idea is this:
```
gen3 = gen1.blend(gen2); // 1:0 2:1 >> 3:0.5 or randomly in range 0 to 1
gen4 = gen1.or(gen2); // 1:0 2:1 >> 4:0 or 4:1
gen5 = gen1.blend(gen2,gen3,gen4) // blend them all
```
It will be maybe better to make it as stand-alone function as:
```
gen3 = blend(gen1,gen2);
gen4 = orPick(gen1,gen2);
gen5 = blend(gen1,gen2,gen3,gen4);
```
another problem is with defining arguments format, there I see two possibilites:
```
gen3 = blend(gen1,gen2); // human centered way
gen3 = blend([gen1,gen2]); // algorithm centered way
```
## Controling dna combination by Geneno template

