This is the core mechanic of the game. It is how elements from other dimensions are
brought into the base reality of the game.

# Key elements used in the implementation

- Light masks
- These were special types of lights that allowed for specific things to be shown while other things were hidden.
- What was to be shown and hidden could be controlled by which *layer* an item existed in.
- A texture dictated the range and shape of the light.
- Physics collisions
- The physics system was used to determine what items were within the sphere of influence of a light mask.
- Like light masks, these were also controlled by layers and masks which dictated which items were affected by the physics system and which items weren't.
- Duck typing functions
- GDScript does not have a concept of interfaces, so instead, we used a system of functions that were expected to exist on objects.
- With this assumption, any item which comes into the sphere of influence of a light mask would have specific functions called on it. If the item didn't support merging spectrums, then it wouldn't have those functions, and it would simply be ignored.
- Lamps are responsible for collision detection with everything else and dictating when things should switch spectrums
- This enabled a central point of control for the entire system. Everything else is responsible for their movement and behavior, and the lamps are responsible for determining when they should be merged in.
- Animation Players
- To offload per-frame code processing, many pre-determined movements were stored as animations and played back.
- This allowed for movements to be processed and played back only when they were needed, and not every frame.

# To be spectrum switching compliant...

Four things are required to be spectrum switching compliant:

1. Be a physics body of some kind (to be detected by the lamp)
2. Implement `on_lamp_entered(spectrums: int)`
3. Implement `on_lamp_exited()`
4. Implement `on_lamp_state_changed(spectrums: int)`

## Be a physics body of some kind

To be recognized by the lamp, the item must have some physics node that can intersect with the field of the lamp. This can be a collision shape, a rigid body, or a kinematic body. Through this physics node, the lamp will call the required functions to request spectrum changes.

## Implement `on_lamp_entered(spectrums: int)`

This function is called when the lamp detects that the item has entered its field of influence. The lamp will pass its state and the item is responsible for handling this information and spectrum shifting appropriately.

## Implement `on_lamp_exited()`

This function is called when the lamp detects that the item has exited its field of influence. No information is passed and the item is expected to handle reverting itself to its original spectrum.

## Implement `on_lamp_state_changed(spectrums: int)`

This function is called on every item within the field of influence of the lamp when the lamp's state changes. The lamp will pass its new state and the item is responsible for handling this information and spectrum shifting appropriately.

# Lamp state

The lamp state is stored as a bitfield. This representation enables the state to be efficiently stored, manipulated, and compared. As a simple integer, the state can also be easily stored and passed around without worrying about serialization.

# Changing spectrums

These two functions are called on the spectrum shifter to change spectrums:

1. `use_spectrum(spectrum: int)`
2. `exclude_spectrum(spectrum: int)`

Other items will simply get a reference to the spectrum shifter and call these functions with the appropriate spectrum identifier.
