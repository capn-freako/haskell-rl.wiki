# Space Efficiency of the `Traversal` Based Design Paradigm

In attempting to run longer and longer (i.e. - more and more games played) trials, for generating better statistics on *expected win probability*, I ran into a pretty wicked space leak in my existing code.

The figure below shows the heap profile for [Git commit ID b68a6...](https://github.com/capn-freako/haskell-rl/commit/b68a65bae5c9467b0590f3a0a07c90e063048f66), my starting point for this work.

![Heap Profile for Git commit ID b68a6...](img/b68a6.png)

In rereading my code I realized that such a heap profile is completely expected, given the nature of my [`playNTimes` function](https://github.com/capn-freako/haskell-rl/blob/b68a65bae5c9467b0590f3a0a07c90e063048f66/app/tictactoe.lhs#L275), which returns *every board state encountered*!

Obviously, I don't need this for calculating expected win probabilities over time.
(I do need to keep this function, as written, to print out game sequences.)
So, I wrote a new function: [`playNTimes'`](https://github.com/capn-freako/haskell-rl/blob/a257476ffb2da0bb41dd1c8ba05f0566e1719f3d/app/tictactoe.lhs#L296), which just returns the winner of each game played.
Using this function instead produced the heap profile shown below.

![Fig. 2 - Heap profile for `playNTimes'`.](img/a257476.png)

