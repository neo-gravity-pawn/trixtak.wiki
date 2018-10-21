## How to integrate specific rules into the general concept
This section is concerned with ideas on how we can implement the quite variable rules of trick taking games into a general framework. This for instance includes determining and comparing the current value of a card.
### Card Values
* Cards have static values (e.g. 13 is higher than 2)
* Cards can have dynamic values (e.g. this is a trump card, and therefore higher, even if the number is lower)
* Card comparison is related to the current state of the trick / game (e.g. the mermaid is lower than a pirate, but not, if a skull king is in the trick - this even applies if the skull king is placed after the mermaid)

From this observations, I suggest:
* determine a value of the card every time dynamically (with reference to the static value and the current state)

Structures that a game should have:
* for the cards: List of color / types (e.g. red, green, pirate), Ordered list of values (e.g. 1,2,3), a special card could defined like (color: special, color: pirate)
* a set of rules that apply to states of the game and specific cards

Example workflow for transfer to trick:
1. player selects a card
2. check if this transfer is valid (rules)
3. if valid, place card in trick and refer to player
4. determine current trick winner (rules)
 * iterate through trick, beginning from the first card
 * have a variable for currently highest card
 * 

