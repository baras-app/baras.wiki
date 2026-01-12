## Timer Accuracy

To evaluate timer and effect duration accuracy we look at two things

1. Timer Appearance: The timer difference between when a game event triggers a timer and when it appears

2. Timer End: The difference between when the game event the timer is tracking occurs and when the timer ends


### Timer Appearance

The appearance of a timer is determined by

1. SWTOR combat log buffering rate - SWTOR only writes to the log file every 1-3 seconds. Events that were written near the start of the buffer will have a greater delay than events that were written to the end of the buffer.
2. Application processing time - BARAS polls the combat log every 30ms and the total time to process a log line is <5ms. There is no perceptible overhead from the application. 

So functionally a timer or tracked effect will appear between 0-3 seconds after the game event happens. 

### Timer Expiration 

BARAS accounts for the timer appearance lag when the timer is render. This means **the timer expiration time is not affected by the SWTOR log buffering**. This means a properly configured timer should expire +/- 200 ms of the actual game event its tracking.

However, effect duration is also effected by 1) the players alacrity and 2) sever lag. For example, a 21 second Kolto probe duration will be condensed to around ~19 seconds if a player has 7.5% alacrity. 

BARAS uses the following formula to estimate the actual in-game effect duration:

$$
\mathrm{EffectDuration} \approx \frac{1}{1 + \text{alacrity}} + \text{serverlag}
$$

Where `alacrity` and `serverlag` are parameters that can be set by the application user. 

## Triggers