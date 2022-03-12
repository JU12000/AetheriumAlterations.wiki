# Weapon Compatibility

## Determining Weapon Compatibility

In order for weapons to be functionally compatible the weapon must be marked playable and the following must be true:

1. The weapon's type, determined by the combination of the weapons Animation Type and Keywords should occur in the first table below
1. Fields in the first table below should match the weapon record exactly.
1. The weapon should not have any scripts attached to it's base form. However additional keywords will be copied to the transmuted weapon.

Fields in the second table below should match the weapon record to be visually compatible, but are not required for functional compatability.

### Weapon Compatibility Table

| Weapon Type | Animation Type |      Keywords      | Attack Multiplier | Detection Sound Level |
| :---------: | :------------: | :----------------: | :---------------: | :-------------------: |
|  Battleaxe  |   TwoHandAxe   | WeapTypeBattleaxe  |         1         |         Loud          |
|     Bow     |      Bow       |    WeapTypeBow     |         1         |        Silent         |
|  Crossbow   |    Crossbow    |    WeapTypeBow     |         1         |        Silent         |
|   Dagger    | OneHandDagger  |   WeapTypeDagger   |         1         |        Silent         |
| Greatsword  |  TwoHandSword  | WeapTypeGreatsword |         1         |         Loud          |
|    Mace     |  OneHandMace   |    WeapTypeMace    |         1         |        Normal         |
|    Staff    |     Staff      |   WeapTypeStaff    |         1         |        Normal         |
|    Sword    |  OneHandSword  |   WeapTypeSword    |         1         |        Normal         |
|   War Axe   |   OneHandAxe   |   WeapTypeWarAxe   |         1         |        Normal         |
|  Warhammer  |   TwoHandAxe   | WeapTypeWarhammer  |         1         |         Loud          |

| Weapon Type |     Impact Data Set     | Block Bash Impact Data Set | Alternate Block Material |  Attack Sound   | Attack Sound (2D) |      Attack Fail      |     Equip Sound     |     UnEquip Sound     |
| :---------: | :---------------------: | :------------------------: | :----------------------: | :-------------: | :---------------: | :-------------------: | :-----------------: | :-------------------: |
|  Battleaxe  |  WPNzAxeLargeImpactSet  |   WPNBashBluntImpactSet    | MaterialBlockBlunt2Hand  |                 |                   |     WPNSwing2Hand     |  WPNBlunt2HandDraw  | WPNBlunt2HandSheathe  |
|     Bow     |   WPNzArrowImpactSet    |    WPNBashBowImpactSet     | MaterialBlockBowsStaves  |                 |                   | WPNSwingBladeMediumSD |    WPNBowDrawSD     |    WPNBowSheatheSD    |
|  Crossbow   |    WPNzBoltImpactSet    |    WPNBashBowImpactSet     | MaterialBlockBowsStaves  | WPNCrossbowFire | WPNCrossbowFire2D | WPNSwingBladeMediumSD |  WPNCrossbowDrawSD  | WPNCrossbowSheatheSD  |
|   Dagger    | WPNzBlade1HandImpactSet |   WPNBashBladeImpactSet    | MaterialBlockBlade1Hand  |                 |                   | WPNSwingBladeMediumSD | WPNBlade1HandDrawSD | WPNBlade1HandSheateSD |
| Greatsword  | WPNzBlade2HandImpactSet |   WPNBashBladeImpactSet    | MaterialBlockBlade2Hand  |                 |                   |     WPNSwing2Hand     |  WPNBlade2HandDraw  | WPNBlade2HandSheathe  |
|    Mace     |   WPNzBluntImpactSet    |   WPNBashBluntImpactSet    |    MaterialBlockBlunt    |                 |                   |  WPNSwingBlunt1Hand   | WPNMace1HandDrawSD  | WPNMace1HandSheatheSD |
|    Staff    |                         |    WPNBashBowImpactSet     | MaterialBlockBowsStaves  |                 |                   | WPNSwingBladeMediumSD | WPNStaffHandDrawSD  | WPNStaffHandSheatheSD |
|    Sword    | WPNzBlade1HandImpactSet |   WPNBashBladeImpactSet    | MaterialBlockBlade1Hand  |                 |                   | WPNSwingBladeMediumSD | WPNBlade1HandDrawSD | WPNBlade1HandSheateSD |
|   War Axe   |    WPNzAxeImpactSet     |    WPNBlockAxeImpactSet    |     MaterialBlockAxe     |                 |                   |  WPNSwingBladeAxeSD   |  WPNAxe1HandDrawSD  |  WPNAxe1HandSheateSD  |
|  Warhammer  | WPNzBlunt2HandImpactSet |   WPNBashBluntImpactSet    | MaterialBlockBlunt2Hand  |                 |                   |     WPNSwing2Hand     |  WPNBlunt2HandDraw  | WPNBlunt2HandSheathe  |
