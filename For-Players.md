# Introduction

Thanks a lot for choosing our EveryXDance mod to play with your modpack. Let me introduce how to edit the config file.

# Common Config

The config file is located in `configs/everyxdance-common.toml`.

## Dance time

Mobs will dance after killing target, surviving from war, or breeding. `MOB_DANCE_TOTAL_TICKS` is how many ticks (20 ticks = 1 second) they will dance. The default value is 320, it means mobs' dance will last for 16 seconds.

Notice that during a mob's dance, it will never attack any other mob until it finishes the dance or gets hurt.

## Enable Dancing

Not all mobs can dance, but you can configure what kinds of mobs are able to dance. Edit `DANCEABLE_MOB_TYPES` and add mob types to let them dance, or remove mob types to make them not to dance. For example, you can only make cats, wolves, pillagers and oceanologers (added from Ocean World Mod) dance by:
```python
DANCEABLE_MOB_TYPES = ["minecraft:cat", "minecraft:pillager", "minecraft:wolf", "oceanworld:oceanologer"]
```

## Disable Dance Animation

If you see any animations you don't like, you can disable them in `DISABLED_DANCE_PRESETS` field.

First, open `latest.log` in client side. Press ctrl+f to search "Dancing Animations" keyword. Then you may see something like this:
```
[Worker-Main-7/INFO] [everyxdance/]: Dancing Animations (size 3):
[Worker-Main-7/INFO] [everyxdance/]: (0) - everyxdance:piglin_dance
[Worker-Main-7/INFO] [everyxdance/]: (1) - everyxdance:subject3
[Worker-Main-7/INFO] [everyxdance/]: (2) - example_dance:chippy_chippy_cat
```

For example, disable "everyxdance:piglin_dance" and "example_dance:chippy_chippy_cat", only keep "everyxdance:subject3" by:
```python
DISABLED_DANCE_PRESETS = ["everyxdance:piglin_dance", "example_dance:chippy_chippy_cat"]
```

## Possibilities

Field `MOB_DANCE_POSSIBILITY_ATTACK` refers to the possibility of dancing in percentage when a mob kills its enermy.

Field `MOB_DANCE_POSSIBILITY_BREED` refers to the possibility of dancing in percentage when a mob breeds.