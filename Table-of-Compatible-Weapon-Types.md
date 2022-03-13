# Armor Compatibility

## Determining Compatibility

In order for armors to be functionally compatible the armor must be marked playable and the following must be true:

1. The armor's type, determined by the combination of at least one keyword and exactly one slot set should occur in the first table below.
1. The armor should not have any scripts attached to it's base form. However additional keywords will be copied to the transmuted armor.
1. Fields in the first table below should match the armor record for that armor type according to the following rules.
1. The armor should contain one set from the valid slot sets listed in the table for that armor type.
1. The armor should contain one or more armor addons which handle the armor addon combinations listed [here](#armor-addon-combinations). Additional armor addons and races are ignored.

Fields in the second table below should match the armor record and all armor addon records to be visually compatible, but are not required for functional compatability. Please note the value for weapon adjust is the minimum value needed not to clip with any combination of transmuted armors of that type. In practice meeting this value may cause weapons to float away from the majority of armors, the value is still listed for clarity.

## Armor Compatibility Table

|   Armor Type   |            Keywords            |      Valid Slot Sets       |
| :------------: | :----------------------------: | :------------------------: |
|     Boots      |           ArmorBoots           |            [37]            |
|    Circlet     |        ClothingCirclet         |            [42]            |
|    Clothes     |  ArmorClothing, ClothingBody   |     [32], [31, 32, 42]     |
|    Cuirass     |          ArmorCuirass          |            [32]            |
|   Gauntlets    |         ArmorGauntlets         |            [33]            |
|     Gloves     |         ArmorClothing          |            [33]            |
|      Hat       |  ArmorClothing, ClothingHead   |       [42], [31, 42]       |
|     Helmet     |          ArmorHelmet           | [31, 42], [30, 31, 42, 43] |
|      Mask      |          ArmorHelmet           |          [30, 42]          |
|    Necklace    | ArmorJewelry, ClothingNecklace |            [35]            |
|      Ring      |   ArmorJewelry, ClothingRing   |            [36]            |
| Shield - Heavy |          ArmorShield           |            [39]            |
| Shield - Light |          ArmorShield           |            [39]            |
|     Shoes      |  ArmorClothing, ClothingFeet   |            [37]            |

|   Armor Type   | Block Bash Impact Data Set  | Alternate Block Material |  Pickup Sound   |   Putdown Sound   | Priority |
| :------------: | :-------------------------: | :----------------------: | :-------------: | :---------------: | :------: |
|     Boots      |                             |                          |                 |                   |    10    |
|    Circlet     |                             |                          |                 |                   |    8     |
|    Clothes     |                             |                          | ITMClothingUpSD | ITMClothingDownSD |    5     |
|    Cuirass     |                             |                          |                 |                   |    5     |
|   Gauntlets    |                             |                          |                 |                   |    10    |
|     Gloves     |                             |                          | ITMClothingUpSD | ITMClothingDownSD |    10    |
|      Hat       |                             |                          | ITMClothingUpSD | ITMClothingDownSD |    10    |
|     Helmet     |                             |                          |                 |                   |    10    |
|      Mask      |                             |                          |                 |                   |    12    |
|    Necklace    |                             |                          | ITMClothingUpSD | ITMClothingDownSD |    3     |
|      Ring      |                             |                          |                 |                   |    5     |
| Shield - Heavy | WPNBashShieldHeavyImpactSet |   MaterialShieldHeavy    |                 |                   |    0     |
| Shield - Light | WPNBashShieldLightImpactSet |   MaterialShieldLight    |                 |                   |    0     |
|     Shoes      |                             |                          | ITMClothingUpSD | ITMClothingDownSD |    10    |

## Armor Addon Combinations

Important: Vampire races must always be in the same armor addon as their non-vampire counterparts.

### Armor Addon 1 - Required\*

- ArgonianRace
- ArgonianRaceVampire
- BretonRace\*
- BretonRaceVampire\*
- DarkElfRace\*
- DarkElfRaceVampire\*
- HighElfRace\*
- HighElfRaceVampire\*
- ImperialRace\*
- ImperialRaceVampire\*
- KhajiitRace
- KhajiitRaceVampire
- ManakinRace\*
- NordRace\*
- NordRaceVampire\*
- OrcRace
- OrcRaceVampire
- RedguardRace\*
- RedguardRaceVampire\*
- WoodElfRace\*
- WoodElfRaceVampire\*

### Armor Addon 2 - Required\* (If Not In Armor Addon 1)

- ArgonianRace\*
- ArgonianRaceVampire\*
- KhajiitRace
- KhajiitRaceVampire
- OrcRace
- OrcRaceVampire

### Armor Addon 3 - Required\* (If Not In Armor Addon 2)

- KhajiitRace\*
- KhajiitRaceVampire\*
- OrcRace
- OrcRaceVampire

### Armor Addon 4 - Required\* (If Not In Armor Addon 4)

- OrcRace\*
- OrcRaceVampire\*
