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

**Effects/Abilities** - the log id **OR** name of the ability. By default BARAS will attempt to resolve ability names to their id.

**Refresh Abilities** - a list of abilities the when cast be the source player will refresh the duration of the effect 

**Color** - the color the effect will appear as if no icon is selected and the color any alert text will appear. (Note raid frames do not display the icons and will always show the effect color) 

**Icon** - Baras will by default resolve ability/effect ids to an associated icon.. It will also resolve english abilityt/effect names to an icon. However if the name is used to resolve a preview icon is not shown. You can override the icon with another by putting in a different id.

* **Show Icon** - Toggles whether or not to display the ability icon if present. Otherwise defaults a square of the chosen color
* **Duration Affected By Alacrity** - adjusts the ability duration based on the given alacrity/lag values. Abilities that tick and offensive cool downs are influenced by alacrity.
* **Fixed Duration** - Ignore `RemoveEffect` events for this ability if it was triggered by an `ApplyEffect`. 
* **Persist Past Death** - Do not remove the effect on player death 
* **Track Outside Combat** - Do not remove effect on combat end 

**Alert Text** text to send to alert overlay
**Alert On** - When to alert. Either when the timer start or the timer expires.

**Audio settings** - Settings for the audio. Same as timers.


## Display Targets

### Effects A and B
<img width="694" height="513" alt="image" src="https://github.com/user-attachments/assets/9b941821-0ed3-4999-aec0-d418852fe066" />

Effects A and B are generic overlays for displaying specific effects. 

The overlays have a variety of customization options. 

**Prioritize Stacked Effects** - Shows the number of charges an ability has as the major number instead of timer when present

### Cooldowns

The Cooldowns overlay is for tracking when abilities or procs come off cooldown. It has a couple unique optioins:

**Display Source** - Display the source of the ability. This can help if attempting to track other player's cooldowns

**Ready State** - How long the effect/ability should remain in a "ready" state after the duration has expired. This will show the effect with blue text displaying "Ready". If the ability/proc occurs again the timer will reset.

### DoT/Debuff Tracker 

The DOT/Debuff tracker displays entries by entity. 

## Effect Duration

However, effect duration is also effected by 1) the players alacrity and 2) sever lag. For example, a 21 second Kolto probe duration will be condensed to around ~19 seconds if a player has 7.5% alacrity. 

BARAS uses the following formula to estimate the actual in-game effect duration:

$$
\mathrm{EffectDuration} \approx \frac{\mathrm{duration}}{1 + \text{alacrity}} + \text{serverlag}
$$

Where `alacrity` and `serverlag` are parameters that can be set by the application user. 