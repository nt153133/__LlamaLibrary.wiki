# OrderBot Tags
Here you will find a list of OrderBot tags that LlamaLibrary contains, what they do, and how to use them. Eventually.

## AutoEquip
Used to basically hit the "Recommended Gear" button in your character pane. `UpdateGearSet` will update the current gearset with this gear. Default is false.

```xml
<AutoEquip UpdateGearSet="false"/>
```

## AutoInventoryEquip
Attempts to find the best gear from your inventory and equips it manually. Used basically for Tuck's profiles.

## AutoLisbethEquip
Used to basically hit the "Recommended Gear" button in your character pane... but does it through Lisbeth for some reason?

```xml
<AutoLisbethEquip/">
```

## BasicTreasureFight
Used to travel to the specified location via Lisbeth, use the Dig command to locate the chest, opens the chest, fights the mobs, then opens the chest again. Only designed to be used with Mystery Maps for Zodiac Weapons profile and has not been tested with any other map types.

```xml
<BasicTreasureFight XYZ="-537.988, 65.3513, 103.668" ZoneId="148" SubZoneId="102" />
```