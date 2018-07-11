A phase represents a specific game state. During a phase, a player is allowed to do some stuffs, but can't do other stuffs.

For example, if you want to create a card game, the "drawing phase" will make the player draw a card, but he won't be allowed to play a card.

In order to define a phase, LudumJS provides a `Phase` class:

```
import { Phase } from 'ludumjs/client';
```

The most basic phase you can define is this one:

```
class MyPhase extends Phase {
    name = 'MyPhase';
}
```
(please note this is TypeScript. If you want to use Vanilla JS, `MyPhase.prototype.name = MyPhase;` would be necessary.)

`Phase` class has three magic methods: `onStart`, `onAction` and `onEnd`.
These methods are automatically called by LudumJS.