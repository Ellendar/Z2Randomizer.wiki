# Palace styles

## Vanilla

The same layout as the base game. If shorten palaces is on, 25% to 50% of rooms in the palace are removed. The only rooms that can be removed are rooms that have exactly 2 exits, and aren't entrance/item/boss rooms.

## Vanilla Shuffle

The same rooms as the vanilla version of that palace, but the structure of them is reordered.

## Reconstructed

The classic generated palace style. A new palace is created from the room pool selected. Rooms can connect anywhere, and the geometry is not guaranteed to make sense. Going left 3 times could put you back where you started.

## Sequential

Like reconstructed, but the palace is laid out on a coordinate grid. Going in a direction takes you in that direction and the only loops are loops that actually are loop-shaped. Palace rooms are placed down one-by-one wherever they will fit. This results in no bias in terms of which rooms get used, but a bias in the shape of the palace based on the available rooms. It also results in more dead ends than other styles.

## Random walk
First a random layout is built, then rooms are placed onto that layout according to their shape. The layout falls on a coordinate grid, so relative direction is preserved. Unlike sequential, this avoids bias in shape, but by creating bias in room selection. Rooms that are among the few rooms of their shape are going to appear a lot more often than rooms of common shapes.

## Chaos
The opposite of sane layouts. Every exit takes you to another room, but the return path is not guaranteed to take you back to the room you came from. It will be possible to visit all rooms via some path. This style does not appear via any random option. Play at your own risk.

## Random(All Same)
A random style (other than chaos) is selected, and all palaces will have that style.

## Random(Per Palace)
For each palace, a random style is selected. Each palace's style may be different.