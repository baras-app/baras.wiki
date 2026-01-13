## Entity Roster

The entity roster is a powerful configuration object that lets you define boss encounters. 

<img width="1485" height="771" alt="image" src="https://github.com/user-attachments/assets/d5243f12-07ac-4785-af52-e38c8fd5132a" />

**Entities must be registered by log id** BARAS will only read the log ids. If an entity appears on multiple difficulties with different ids, all must be added for the entity to be recognized on all difficulties. 

The Name of the entity doesn't have to match the in-game name. This can be a shorthand; e.g. Dread Master Bestia can be called Bestia. Once an entity is defined on the roster the name can be used as a selector for triggering timers, phases, and counters. BARAS will automatically resolve entity roster names to their corresponding IDs.

**Is Boss** - Whether or not an entity should be counted towards Boss DPS 

**Show on HP Overlay** - toggles entity display on boss HP overlay

**Triggers Encounter** - The presence of this entity will load the encounter definition. No definitions will load until an entity on the roster triggers the encounter. This allows non-boss entities that are unique to the encounter to load timers and phases even before the actual boss may appear. 

**Is Kill Target** - The death of all kill targets ends the encounter.

## Phases

## Counters

## Challenges

## Timers

