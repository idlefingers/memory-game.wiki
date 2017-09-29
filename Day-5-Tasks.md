## TASK: Matching cards

In our `checkIfCardsMatched` in the Game component, we have an array with potentially two items in, and we need to check if they were the same.

- Add a new property to the card state in the setupGame function called `isMatched` with a default value of `false`.

- Back in the `checkIfCardsMatched` function, use an if statement to check if the first item in the `flippedCards` array's src is the same as the second item in the array's src

- If they were the same, we need to update the state again to mark the cards which are flipped as matched (by setting `isMatched = true`. You will also probably want to set `isFlipped = false` so you don't end up with more than 2 flipped cards..

- Use the debugger to check that when cards are matched, their `isMatched` 

- Finally, use CSS to hide cards which have been matched.
