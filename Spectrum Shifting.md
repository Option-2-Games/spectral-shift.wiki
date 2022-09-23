This is the core mechanic of the game. It is how elements from other dimensions are
brought into the base reality of the game.

This mechanic works by determining what elements intersect the sphere of
influence of a spectrum shifting lamp and communicates these changes directly
to those items. It is then up to the unique implementation of these items to
determine how they react to the changes.

# Implementation Elements

- Light masks
  - These are special types of lights that allowed for specific things to be
    shown while other things were hidden.
  - *Layers* are used to determine which items will be "lit" by lights.
  - A texture dictates the range and shape of the light.
- Physics collisions
  - The physics system is used to determine what items are within the sphere of
    influence of a light mask.
  - Like light masks, layers are used to dictate which items are affected by the
    physics system.
- [Duck typing functions](https://docs.godotengine.org/en/stable/tutorials/scripting/gdscript/gdscript_advanced.html?highlight=Duck%20typing#duck-typing)
  - GDScript does not have function interfaces. Instead, we call a set of
    functions that are expected to exist on objects.
  - With this assumption, any item which comes into the sphere of influence of a
    light mask would have specific functions called on it. If the item didn't
    support merging spectrums, then it wouldn't have those functions, and it would
    simply be ignored.
  - Lamps are responsible for collision detection with everything else and
    dictating when things should switch spectrums.
  - This enables a central point of control for the entire system. Everything
    else is responsible for their movement and behavior, and the lamps are
    responsible for determining when they should be merged in.
- [Animation Players](https://docs.godotengine.org/en/stable/classes/class_animationplayer.html?highlight=Animationplayer)
  - To offload per-frame code processing, many pre-determined movements are
    stored as animations and played back.
  - This allowed for movements to be processed and played back only when they
    were needed, and not every frame.

# Requirements to be Spectrum Shifted

Four things are required for an item to switch spectrums:

1. Be a physics body of some kind (to be detected by the lamp)
1. Implement `on_lamp_entered(spectrums: int)`
1. Implement `on_lamp_exited()`
1. Implement `on_lamp_state_changed(spectrums: int)`

For an example of how to implement these, see [`demo_block.gd`](https://github.com/Option-2-Games/Spectral-Shift/blob/main/tests/scenes/spectrum_shifting/demo_block.gd)

## Be a physics body of some kind

To be recognized by the lamp, the item must have some physics node that can
intersect with the field of the lamp. This can be a collision shape, a rigid
body, or a kinematic body. Through this physics node, the lamp will call the
required functions to request spectrum changes.

## Implement `on_lamp_entered(spectrums: int)`

This function is called when the lamp detects that the item has entered its
field of influence. The lamp will pass its state and the item is responsible
for handling this information and spectrum shifting appropriately.

## Implement `on_lamp_exited()`

This function is called when the lamp detects that the item has exited its
field of influence. No information is passed and the item is expected to handle
reverting itself to its original spectrum.

## Implement `on_lamp_state_changed(spectrums: int)`

This function is called on every item within the field of influence of the lamp
when the lamp's state changes. The lamp will pass its new state and the item is
responsible for handling this information and spectrum shifting appropriately.

# Lamp state

The lamp state is stored as a bitfield. This representation enables the state
to be efficiently stored, manipulated, and compared. As a simple integer, the
state can also be easily stored and passed around without worrying about
serialization.

For more information on how the lamp state is stored, see [`_lamp_state`](https://option-2-games.github.io/Spectral-Shift/#File:spectrum_lamp.gd:_lamp_state)

Managing the states of these bits is simplified by the use of the
[`Spectrum` enum](https://option-2-games.github.io/Spectral-Shift/#File:constants.gd:Spectrum).
This enum is used to represent the different spectrums that can be used in
the game. To access the appropriate bit for a given spectrum, left shift a `1`
by the value of the enum value. For example, to get the bit for the red
spectrum, you would do `1 << Constants.Spectrum.RED`. This will give you the
bit `0b0010` which can then be applied as a mask on `_lamp_state` to manipulate
the state.

# Changing spectrums

These two functions are called on the spectrum shifter to change spectrums:

1. [`use_spectrum(spectrum: int)`](https://option-2-games.github.io/Spectral-Shift/#File:spectrum_lamp.gd:use_spectrum)
1. [`exclude_spectrum(spectrum: int)`](https://option-2-games.github.io/Spectral-Shift/#File:spectrum_lamp.gd:exclude_spectrum)

Other items will simply get a reference to the spectrum shifter and call these
functions with the appropriate spectrum identifier.
