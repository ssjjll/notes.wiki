how to size a bet in a game?

Kelly criterion
bet a fixed fraction of capital in every game.
the optimal value of the fraction is the one that makes the log return maximal.

when playing games for many times. log return is going to be a sum of log return of each game which is idd.
log return is approximately normal when N is large, average ~ N, variance ~ N. 

In practical cases when return of each game is small, 

E(ln(1 + f * r)) ~ E(f * r - 0.5 * f^2 * r^2)

f_k ~ E(r) / E(r^2) ~ Sharpe / dev

Some numerical examples:
* biased coin, 50.5% up versus 49.5% down, each game return is 1%, dev ~ 1, so bet 1% of capital
* return is 10%, dev is 5%,  f_k = 40, yes you are right, this is leverage of 40.

To be more conservative,  might use half Kelly leverage in pratical







