# Character Controller
Disclaimer: it’s vital that the character controller feels exactly the same between 2D and 3D.

## Movement

* _Press input_ → the character starts moving without delays.
    * Speed is constant the whole time.
    * There isn’t a distinction between walking and running; the character moves at a pace that’s in between the two modes.
* _Realease input_ → the character stops moving without delays.
* _Change direction while moving_ → the character turns to the new direction without delays.

## Jump

* _Press input_ → the character jumps without delays.
    * Height changes based on the duration of input pressing (Hollow Knight style).
    * Physics of the jump isn’t too floaty and neither too heavy; the character remains in the air for a couple of frames to allow for a bit of maneuverability (Hollow Knight is once again a solid reference).
* _Jumping while moving_ → long jump (distance is determined by the duration of input pressing).
    * Long jump can be generated only after a ~1 second delay after the character has started moving. It’s impossible to generate a long jump by pressing the movement and jump inputs at the same time.

## Shadow Switch

- *Press input when standing beside a heavily lit wall* →