## Overview

BARAS has a rich ability and effect tracking system 

<img width="900" height="600" alt="image" src="https://github.com/user-attachments/assets/6c4cf737-cbe9-4a98-acd9-a6b90fef8fd1" />


## Settings

**Name** - The display name in the Application UI. If `Display Text` is empty the name is displayed on the overlay.

**Display Text** - Text to display on the UI. This allows the user to create multiple entries for the same effect with different names but choose what to display. If blank, default to name.

**Display Target** - The overlay this effect should be displayed on. If None the effect will not be displayed.

**Trigger** - Triggers can be based on when an effect is applied or removed or when an ability is cast. 

By default when `Effect Applied` is the chosen trigger, the effect will be automatically removed from the overlay when it is recorded as removed in game. 

Ability Cast are automatically considered fixed duration since there is no corresponding removal effect. This trigger is intended to be used for cooldowns.

**Source** - Filters caster of the effect/ability

**Target** - Filters the target of the effect/ability

* **Show Icon** - Toggles whether or not to display the ability icon if present. Otherwise defaults a square of the chosen color
* **Duration Affected By Alacrity** - adjusts the ability duration based on the given alacrity/lag values. Abilities that tick and offensive cool downs are influenced by alacrity.
* **Fixed Duration** - Ignore `RemoveEffect` events for this ability if it was triggered by an `ApplyEffect`. 
* **Persist Past Death** - Do not remove the effect on player death 
* **Track Outside Combat** - Do not remove effect on combat end 

### Triggers

### Filters 

### Options 


## Display Targets

### Cooldowns


### DoT/Debuff Tracker 


### Effects A and B


## Effect Duration

However, effect duration is also effected by 1) the players alacrity and 2) sever lag. For example, a 21 second Kolto probe duration will be condensed to around ~19 seconds if a player has 7.5% alacrity. 

BARAS uses the following formula to estimate the actual in-game effect duration:

$$
\mathrm{EffectDuration} \approx \frac{1}{1 + \text{alacrity}} + \text{serverlag}
$$

Where `alacrity` and `serverlag` are parameters that can be set by the application user. 