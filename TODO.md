# Left Until 1.0
- Add in some code to prevent the payload from spinning wildly. Pitch is currently limited to 45 degrees, but it shouldn't be.
- Add fields for healing or damage per second for assistants and blockers.
- Convert "should glow" properties to spawnflags.
- Customizable payload sound.
- Mark methods on mixin classes which aren't intended to be called from outside code as private.
- More targeted `base()` use in the `.fgd` file.

# Post 1.0
- Some way of triggering another entity when the payload starts, stops, or otherwise changes state.
- Backwards movement, "roll-back" flag for `path_nodes` (or another approach).
