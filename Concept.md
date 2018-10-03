## Basic concepts
Ok, let's figure out what basic concepts should be implemented.

Very generally spoken,a trick card game has:
* state (e.g. the trump color is red)
* rules with respect to the state (e.g. a certain card must fit to the current trick color)
* stages (e.g. counting points, playing trick, switching current player,...)
* different objects (e.g. card, player, trick, hand, stock...)
* objects can change state (e.g. change of the trump color)
* actions with respect to rule (e.g. putting a card into the trick)


## v01: Top down
Ok, first try (actually the second, but let's pretend)...Using TDD we start with the game and figure out the details along the way.

## Additional material
 * Card terms: https://en.wikipedia.org/wiki/Glossary_of_card_game_terms
 * Terminal color rendering: https://misc.flogisoft.com/bash/tip_colors_and_formatting