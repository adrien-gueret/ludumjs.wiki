A phase represents a specific game state. During a phase, a player is allowed to do some stuffs, but can't do other stuffs.

For example, if you want to create a card game, the "drawing phase" will make the player draw a card, but he won't be allowed to play a card.

In order to define a phase, LudumJS provides a `Phase` class:

```js
import { Phase } from 'ludumjs/client';
```

The most basic phase you can define is this one:

```ts
class MyPhase extends Phase {
    static id = 'MyPhase';
}
```
_Please note this is TypeScript. If you want to use Vanilla JS, `MyPhase.id = MyPhase;` would be necessary._

`Phase` class has three magic methods: `onStart`, `onAction` and `onEnd`.
These methods are automatically called by LudumJS.

## onStart

This method is called when the phase starts.
A phase starts when we call the methods `start` or `goToPhaseById` of the `Game` instance.

`onStart` receives as argument whatever you pass to these methods: 

```ts
import { Game, Phase } from 'ludumjs/client';

// Define "HelloPhase"
class HelloPhase extends Phase {
    static id = 'HelloPhase';

    onStart(name) {
        console.log(`Hello ${name}!`);
    }
}

// Create an instance of LudumJS game
const myGame = new Game(document.getElementById('my-game-container'));

// Register HelloPhase
myGame.registerPhase(HelloPhase);

myGame.start('World'); // Go to first registered phase (prints "Hello World!")
// The line below is the exact equivalent of the line above
myGame.goToPhaseById('HelloPhase', 'World'); // Go directly to HelloPhase (prints "Hello World!")
```


