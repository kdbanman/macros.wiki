### Macros
-----------------

This is an in development game whose working title, macros, is a play on the word macroscopic.

In macros, you indirectly control a warring supercreature.

##### World

The world is a grid of hexagons, and it is a cellular automaton.  Hexagons are chosen because they are the most circular regular 2D tiling.  This means that information propagation through the automaton is the most isotropic of any regular 2D tiling.  There are [methods](http://www.conwaylife.com/wiki/SmoothLife) for effectively continuous and isotropic information propagation, but they seem hard and maybe expensive.  Also hexagons are awesome.

##### World Cells

A World Cell holds stuff for each Colony.  A player plays a Colony.  A Colony is made up of tiny Creature Cells and the stuff associated with them, like Movement Hormone.  Creature Cells have some basic behaviors: they move towards Movement Hormone, and they tend to disperse if they get too dense.  When they encounter another Colony, they have one more basic behavior: they will attack enemy Creature Cells.

> Programmer's note:
> In the codebase, a `WorldCell` holds a `ColonyCell` for each `Colony` in the game.  It is the `ColonyCell` that actually holds the state (hormone & creature density, etc).

---------------------

#### Brainstorming

Movement Hormone

- dissipates/evaporates over time
- *could* spread to neighboring world cells

Creature Cells

- could move faster in contact with enemy Movement Hormone
- could allow higher density when under attack