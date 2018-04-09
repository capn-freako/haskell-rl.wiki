# Space Efficiency of the `Traversal` Based Design Paradigm

In attempting to run longer and longer (i.e. - more and more games played) trials, for generating better statistics on *expected win probability*, I ran into a pretty wicked space leak in my existing code.

The figure below shows the heap profile for [Git commit ID b68a6...](https://github.com/capn-freako/haskell-rl/commit/b68a65bae5c9467b0590f3a0a07c90e063048f66), my starting point for this work.

![Fig. 1 - Heap Profile for Git commit ID b68a6...](img/b68a6.png)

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

And I see that the *primitive/basicUnsafe...* allocator lies at the bottom of a function call stack that originates in my new `playNTimes'` function.
(Note that the labels in heap profile plots are printed backwards, with the lowest element of the function call stack printed first, followed by its parent, etc.)
Note that the 12 entries into `playNTimes'` match the 12 spikes in the heap profile and the 12 time series plots I'm generating. (3 graphs with 4 plots each; See [this link](https://capn-freako.github.io/haskell-rl/index.html) and scroll to the bottom.)

Here is the code for `playNTimes'`:

```haskell
playNTimes' :: Monad m
            => Integer   -- Number of games to play.
            -> Double    -- Learning rate.
            -> Policy m  -- Learner's policy.
            -> Policy m  -- Opponent's policy.
            -> m [Winner]
playNTimes' n r p p' = evalStateT (traverse nxt [1..n]) initProbs
 where nxt _ = do wps <- get
                  bs  <- lift $ play p p' wps
                  let !wps' = updateProbs r wps bs
                  put wps'
                  return $ winner $ last bs
```

To generate the list of winners, `playNTimes'` is using a `Traverse` of a rather complex `Monad` (`nxt`) across a list of integers ranging from 1 to `n`, the number of games to be played.
And it is this number, `n`, that I'm making larger and larger, as I try to generate better statistics.
And this is causing a lot of thunks to be constructed and then sequentially evaluated.
And this is bad, because I really don't need laziness here; everything I construct is going to *have* to be evaluated.

To try and fix this, I abandoned the `Traversal` idiom and wrote an explicit tail recursion, instead.
I called my new function: `calcWinAves`, and its code is shown below.

```haskell
import qualified Data.Vector.Unboxed as V

calcWinAves :: Monad m
            => Int       -- Moving average window size.
            -> Integer   -- Number of games to play.
            -> Double    -- Learning rate.
            -> Policy m  -- Learner's policy.
            -> Policy m  -- Opponent's policy.
            -> m [Double]
calcWinAves m n r p p' = calcWinAves' initProbs (V.replicate m 0) 0 [] m n r p p'
            >>= \xs -> return (drop m xs)
calcWinAves' :: Monad m
             => WinProbs         -- current win probabilities
             -> V.Vector Double  -- averaging window storage
             -> Double           -- current expected win probability
             -> [Double]         -- expected win probabilities
             -> Int
             -> Integer
             -> Double
             -> Policy m
             -> Policy m
             -> m [Double]
calcWinAves' wps xs acc ys m n r p p'
  | n == 0    = return $ reverse ys
  | otherwise = do bs <- play p p' wps
                   let !wps' = updateProbs r wps bs
                       !y    = ((/ (fromIntegral m)) . winnerToProb . winner . last) bs
                       !acc' = acc + y - V.last xs     -- Update the running average.
                       !xs'  = y `V.cons` (V.init xs)  -- Shift y in and oldest element out.
                   calcWinAves' wps' xs' acc' (acc : ys) m (n - 1) r p p'
```

Changing to this new function produced the following heap profile:

![Fig. 3 - Heap profile for `calcWinAves`.](img/f5d3d9a.png)

My space leak is fixed, but at the cost of some really ugly code! :(

**Question: Is it possible to thread strictness annotations through a traversal, so as to get the best of both worlds (i.e. - succinct and elegant code, but with some laziness surgically removed)?**
