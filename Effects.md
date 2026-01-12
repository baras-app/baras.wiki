## Effect Duration

However, effect duration is also effected by 1) the players alacrity and 2) sever lag. For example, a 21 second Kolto probe duration will be condensed to around ~19 seconds if a player has 7.5% alacrity. 

BARAS uses the following formula to estimate the actual in-game effect duration:

$$
\mathrm{EffectDuration} \approx \frac{1}{1 + \text{alacrity}} + \text{serverlag}
$$

Where `alacrity` and `serverlag` are parameters that can be set by the application user. 