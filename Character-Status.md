## Health

Every DayZ character has a global health stat of 100HP, once you hit 0HP your character dies. Your global health is reduced when a body part (or multiple) take damage.

Global Health is what you are shown in your HUD. There are 5 different stage to the icon:

| Icon | Health Range |
|---|---|
|![fullHealth](https://raw.githubusercontent.com/RedemptionUK/RedemptionWiki/main/Wiki/Custom_Health_1.jpg)| 100 - 80 |
|![fullHealth](https://raw.githubusercontent.com/RedemptionUK/RedemptionWiki/main/Wiki/Custom_Health_2.jpg)| 79 - 50 |
|![fullHealth](https://raw.githubusercontent.com/RedemptionUK/RedemptionWiki/main/Wiki/Custom_Health_3.jpg)| 49 - 30 |
|![fullHealth](https://raw.githubusercontent.com/RedemptionUK/RedemptionWiki/main/Wiki/Custom_Health_4.jpg)| 29 - 15 |
|![fullHealth](https://raw.githubusercontent.com/RedemptionUK/RedemptionWiki/main/Wiki/Custom_Health_5.gif)| 14 - 1 |
|![fullHealth](https://raw.githubusercontent.com/RedemptionUK/RedemptionWiki/main/Wiki/DeadTemp.png)| 0 | None | ... |

However it is not always as simple as `global health - damage taken` because different body parts behave in different ways.
The table below shows these stats:

| Zone | Local Health | Damage Transfer | Fatal |
|---|---|---|---|
| Head | 33HP | 200% | Yes |
| Torso | 100HP | 100% | No |
| Arms | 100HP | 33% | No |
| Legs | 100HP | 33% | No |
| Hands | 100HP | 10% | No |
| Feet | 100Hp | 10% | No |

- **Local Health**: How much HP that local zone has until it is considered 'dead'
   - This only actually affects the Head zone in the current build of DayZ
- **Damage Transfer**: How much of the damage inflicted upon this zone is transferred to the Global Health Pool
- **Fatal**: Whether your character will die once the local health of this zone hits 0HP

There is another factor that changes how much damage you take and that is your [armour/equipment](https://github.com/RedemptionUK/RedemptionWiki/wiki/Weapon-and-Ammo-Balancing---Meta#armour).

Damage is calculated roughly as so:

`Damage Received * Equipment Protection (if applicable) * Damage Transference`

- Where Damage Transference is a decimal 0-1 (50% = 0.5, 33% = 0.33) 


