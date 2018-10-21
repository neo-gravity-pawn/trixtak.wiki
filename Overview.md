## Basic concepts
Ok, let's figure out what basic concepts should be implemented.

Very generally spoken,a trick card game has:
* state (e.g. the trump color is red)
* rules with respect to the state (e.g. a certain card must fit to the current trick color)
* stages (e.g. counting points, playing trick, switching current player,...)
* different objects (e.g. card, player, trick, hand, stock...)
* objects can change state (e.g. change of the trump color)
* actions with respect to rule (e.g. putting a card into the trick)

* [[Concept Details | Concepts]]


## v01: Top down
Ok, first try (actually the second, but let's pretend)...Using TDD we start with the game and figure out the details along the way.

### Story 01:
The result of this sprint should be a bare bone "game", where you can only put a card from your hand to the trick with a basic rule applied: the color must fit to the trick color, except for when you don't have the trick color. Thus we need a trick, a hand, cards with colors (not even numbers) and rules, rules checking and an way to transfer a card from the hand to the trick...does this sound to be to much for one sprint? It kind of does...well, we will see... **DONE**

### Story 02:
The result of this sprint should be a way to determine the current trick winner. This only needs to work for standard cards (e.g. color, number). Thus, we need a rudimentary player object and a way for evaluating the value of a card with respect to a specific game.

## Additional material
 * Card terms: https://en.wikipedia.org/wiki/Glossary_of_card_game_terms
 * Terminal color rendering: https://misc.flogisoft.com/bash/tip_colors_and_formatting