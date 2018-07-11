A phase represents a specific game state. During a phase, a player is allowed to do some stuffs, but can't do other stuffs.

For example, if you want to create a card game, the "drawing phase" will make the player draw a card, but he won't be allowed to play a card.

In order to define a phase, LudumJS provides a `Phase` class.