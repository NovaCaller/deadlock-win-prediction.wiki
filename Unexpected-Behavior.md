# Timestamping 

For each match, each of the player stats during a game is recorded in certain time-intervals. This we refer in this context to as "**timestamping**".

For example, until the first 15 minutes, each of the players stats are recorded **each 3 minutes**. After that, they are recorded **each 5 minutes**.

What is also interesting is that this 5 minute interval may be less than that; if the match ends before that 5 minute interval is over, instead the player stats at the end are recorded once more (for our purposes, it does not make much sense to make use of this information). 

The peculiar thing here is, that the interval may also be more. What is meant by that, for example, if the next 5 minute interval to record player's stats at is at 2400s, and the match ends at 2459s, only the match ending is recorded. It is very much unknown why that is the behavior, and how close the match end needs to be to an recording interval.

