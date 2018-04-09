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

A drastic improvement to be sure (an order of magnitude, in fact), but the "spikiness" of the heap profile suggests I'm still hanging on to stuff I don't need.
To hone in on the source of these allocations (because the label, "primitive/basicUnsafe...," didn't really mean much to me), I turned to the profiling output.
Here is that output sorted on *inherited allocations*:

    .                                       individual      inherited
    COST CENTRE                  entries  %time %alloc   %time %alloc
    _________________________________________________________________
    MAIN                               0    0.0    0.0   100.0  100.0
     main                              0    0.0    0.0    92.9   96.1
      getWins                          3    0.0    0.0    76.3   86.1
       getWins.\                      12    0.0    0.0    76.3   86.1
        playNTimes'                   12    0.0    0.0    75.9   85.6
         playNTimes'.nxt              12    0.1    0.0    75.9   85.6
          playNTimes'.nxt.wps'     12000    0.0    0.0    13.7   49.1
           updateProbs             12000    0.1    0.1    13.7   49.1
            updateProbs.adj        73109    0.4    0.1    13.4   48.9
             basicUnsafeNew        73109    0.0    0.0     7.1   47.5
              primitive            73109    7.1   47.5     7.1   47.5
          play                     12000    0.0    0.0    60.2   35.3
           unfoldM                 97109    0.4    0.2    60.2   35.3
            play.step              97109    0.1    0.0    59.8   35.1
             move                  97109    0.1    0.0    35.5   20.6
             done                  97109    0.1    0.0    24.3   14.5
    {snip}
