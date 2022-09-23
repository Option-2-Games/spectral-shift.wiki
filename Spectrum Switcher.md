The switcher is the main interface for players to change the spectrum they
interact with. The alternative method is deploying \[\[Spectrum Crystals\]\].

# Implementation Elements

- [Sprites](https://docs.godotengine.org/en/stable/classes/class_sprite.html?highlight=sprite)
  - Image textures of the segments.
  - Are imported as white and colored using `modulate`.
  - The full circle is made from individual segments.
- [`SceneTreeTween`](https://docs.godotengine.org/en/stable/classes/class_scenetreetween.html?highlight=scenetreetween)
  - Built-in tween node for each scene for running "fire and forget"
    animations.
- [Labels](https://docs.godotengine.org/en/stable/classes/class_label.html?highlight=label)
  - UI label element for the "ON"/"OFF" text.
- Access to a Spectrum Lamp object
  - Must be provided the `NodePath` to a `SpectrumLamp` in the scene

# How it works

The player clicks anywhere on the screen to summon the switcher. Once they
select a spectrum, the [`exclude_spectrum(spectrum: int)`](https://option-2-games.github.io/Spectral-Shift/#File:spectrum_lamp.gd:exclude_spectrum)
function is called on the `SpectrumLamp` object.

## How does selection work

To make a selection the player must drag their mouse outside the center circle
and over (or past) one of the spectrum segments. Once a segment is hovered
over, an intermediate [`_selecting_spectrum`](https://option-2-games.github.io/Spectral-Shift/#File:spectrum_switcher.gd:_selecting_spectrum)
variable is set. This will be changed during the selection process. Once the
player releases the mouse, the selection is saved into the
[`_selected_segment`](https://option-2-games.github.io/Spectral-Shift/#File:spectrum_switcher.gd:_selected_spectrum)
variable and the decision is passed onto the `SpectrumLamp` object.

If the player drags their mouse back into the center circle and does not pass
any of the spectrum segments, the selection is considered canceled and the
[`_selected_segment`](https://option-2-games.github.io/Spectral-Shift/#File:spectrum_switcher.gd:_selected_spectrum)
variable remains unchanged.

## How calculating which segments are selected works

After the player clicks on the screen and the switcher opens, the player
will drag their mouse around. The angle between the mouse and the vector
(-1, 1) is calculated and used to determine which segments are selected. In
Godot's coordinate system, negative X is to the left and positive Y is
downward, so the vector (-1, 1) is down and to the left.

Depending on the angle *t* calculated, the respective segment is considered
selected:

- Red: 0º ≤ *t* \< 90º
- Green: 90º ≤ *t* \< 180º
- Blue: -180º ≤ *t* \< -90º
- Turn off lamp: -90º ≤ *t* \< 0º

## Animating the cover

Each spectrum is a target rotation for the cover to reach.

- Red: 180º
- Green: 270º
- Blue: 0º
- OFF: 90º

To ensure the cover turns in the right direction when turning (i.e. from green
to blue the cover shouldn't turn 270º back to 0º and instead turn towards 360º
), the cover's rotation will have 360º added or subtracted from its initial
value so it's shortest path transition to the next spectrum is in the
appropriate direction.
