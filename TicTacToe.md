# Exploring RL Tic-Tac-Toe Example

## Current results

The plots, below, were generated from Git commit ID **1f9b5b20e2ef9c77eebdb1c742dca05e84737821**.

![Model Free](img/plot1b.png)

![Model Based (Learner Only)](img/plot2b.png)

![Model Base (Both)](img/plot3b.png)

## Questions

The plots, above, suggest the following questions:

1. In the _Model Free_ plot:

    1. Why does there appear to be no learning taking place in, and very little difference between, the _? vs. Random_ plots?
    1. Why does the _Explorer vs. Greedy_ plot lead the _Greedy vs. Greedy_ plot?

1. In the _Model Based (Learner Only)_ plot:

    1. Is the apparent improvement in the _Explorer vs. Random_ plot real?
    If so, what causes it?

1. In the _Model Based (Both)_ plot:

    1. Why the extreme acceleration in the decay of both _? vs. Greedy_ plots?
    1. Is the apparent penalization of the exploring learner, when the opponent has access to the model, real?
    If so, what causes this?

## Some things to try

Here are some things we could try, to help answer these questions:

1. Let the opponent begin the game.

    Looking at the _Greedy vs. Random, model free_ games, there appears to be quite an advantage to going first.
    Perhaps, the learning will be more apparent, if the Learner starts from the disadvantaged position of going second?

1. Plot the _degree of learning_ as a function of episode.

    It might help to "see" how the rate of learning is changing as time progresses.
    One way to show this might be to plot the average variance of the _win probabilities_ vector.
    (i.e. - distance squared / length)

1. Add a plot showing _cummulative wins_, as this is the true goal of reinforcement learning.

1. Experiment with different learning rates and exploration probabilities.

## Results of trying some things

1. _Let the opponent begin the game._
1. _Add a plot showing **cummulative wins**, as this is the true goal of reinforcement learning._

The plots below show the effect of letting the opponent begin the game.
They also:

- Have an additional trace: the cumulative number of learner wins.
- Have extended run length (100,000 episodes).

![Model Free](img/plot1d.png)

![Model Based (Learner Only)](img/plot2d.png)

![Model Base (Both)](img/plot3d.png)

## Observations

1. With the opponent starting the game, the _? vs. Greedy_ plots aren't very interesting, and I haven't plotted them.  
(They all decay to zero almost immediately.)

1. In the second plot, above, we see the first signs of the *explorer* clearly outperforming the *greedy learner*.

1. In the first plot, above, the *explorer* appears to be gaining on the *greedy learner*.
I'll have to try doubling the run length and see what happens.

1. When both *learner* and *opponent* are model based (third plot, above), it looks like the *greedy learner* has the clear advantage.

**ToDo Items:**

1. Double the run length and observe the effect of this on the first plot.

