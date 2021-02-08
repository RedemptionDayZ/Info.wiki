## Health

Every DayZ character has a global health stat of 100HP, once you hit 0HP your character dies. Your global health is reduced when a body part (or multiple) take damage.

Global Health is what you are shown in your HUD. There are 5 different stage to the icon:




However it is not always as simple as `global health - damage taken` because different body parts behave in different ways.
The table below shows these stats:

| Zone | Local Health | Damage Transfer | Fatal |
|---|---|---|---|
| Head | 33HP | 100% | Yes |
| Torso | 100HP | 100% | No |
| Arms | 100HP | 33% | No |
| Legs | 100HP | 33% | No |
| Hands | 100HP | 10% | No |
| Feet | 100Hp | 10% | No |

- **Local Health**: How much HP that local zone has until it is considered 'dead'
   - This only actually affects the Head zone in the current build of DayZ
- **Damage Transfer**: How much of the damage inflicted upon this zone is transferred to the Global Health Pool
- **Fatal**: Whether your character will die once the local health of this zone hits 0HP

The damage calculated is roughly done as so:

`Damage Received * Equipment Protection * Damage Transference`

Where Damage Transference is a decimal 0-1 (50% = 0.5, 33% = 0.33)

So to give some scenarios where this is shown:
- Character is wearing no armour, gets shot by a .308 Winchester round (110DMG) in the chest
    - The Torso has 100% damage transference so it takes all 110DMG away from your global HP leaving you with -10HP so your character dies
- Character is wearing a plate carrier, gets shot by a .308 Winchester round (110 DMG) in the chest. The damage
