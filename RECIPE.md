## Tools
Claude Code with Claude Opus 5.6 and Claude Fable 5.2. A three-agent team (dev, design, QA) ran as sub-agents under one orchestrating session. Fable 5.2 did the design phase: rules, a prototype simulation with bots, the art direction sheet and the module contract. Opus 5.6 built the game core and the four design modules (art, font, effects, sound) at the same time, then integrated, tested and fixed them. The machine had no Node, so the build is a small Python script, pure game logic ran in `jsc`, and browser tests ran in headless Chrome. The result is one HTML file using Canvas 2D and Web Audio, with no external files or libraries.

## Concept
HUSHPURR is a match-3 about being quiet. You are a small house ghost tidying a haunted mansion while a huge black cat sleeps beside the board. It looks like horror and feels like a lullaby: there is no timer, only the cat's sleep, and every noise takes some of it away. When it runs out, the cat wakes up. The picture is black and white silhouettes plus one amber accent, and amber always means sleep and quiet.

## Ideas
- The cat's breath is the timing input. Swap while it purrs out and the noise is masked; swap while it breathes in and it hears a thud. If you miss the moment, the next breath is seconds away.
- Gravity can flip. Quiet swaps earn a tilt (three in the early rooms, eight to ten later) that sends everything sliding the other way. The game shows how many pieces it will clear before you press.
- Chains are the reward. Each step raises a lullaby by one note, hangs a paper moon above the board and gives sleep back.
- The board is never full. Pieces pile up toward the low side, because flipping a full board would move nothing.
- The ghost is the cursor. It sits under the pieces, shows grey hatching that closes in as the quiet moment comes, turns amber only when a swap is free, and closes its eyes when it is safe.
- While the floor is flipped the board stays inverted, white on black, so the current gravity is always visible.

## Game flow
Title → a guided first room that freezes at the right moment and waits for the button shown → eight more rooms, each with items to collect → a choice of one upgrade out of three between rooms → later rooms add piles that can topple and a cat that rolls over → ending after the bedroom. Sleep carries over from room to room with a small refill. If the cat wakes, the run ends and the best score is kept in the browser.

## Implementation tips
- Use one breath function for everything: the judgement, the rug border, the ghost, the cat's body and the start of each music bar. Then the picture and the sound can never disagree with the rule.
- Do not stop the breath clock during hit-stop or slow motion. Put those pauses inside the simulation's timeline, or the rhythm drifts.
- Write the simulation as a pure, seeded, fixed-step module and let bots play hundreds of runs before drawing. Include a masher, a player who ignores the breath and one who only does what the screen says.
- Switch each mechanic off and compare finish rates. If nothing changes, the mechanic is decoration.
- With a single accent colour, pieces must differ by outline and by how they are filled. We compared their masks at 34 pixels and redrew any pair that overlapped too much.
- Teach by freezing time: stop on the exact moment, light up only the target and run the real input when the player presses it. Test this at 144 Hz and 240 Hz too; our first version ignored input at the freeze on fast screens.
- Let the quiet moment be audible. Bass, pad, melody and a low purr enter only on the out-breath, so the rhythm can be felt without looking.
- Poll the gamepad every frame but queue presses until the next simulation tick, use separate on and off thresholds for the stick, and pause when the pad is unplugged.
- Keep board markers in the cell border so they never cover a piece.
