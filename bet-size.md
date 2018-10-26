# how to size a bet if we play a single game for many times ?

_Kelly criterion_

Bet a fixed fraction of capital in every game.
The optimal fraction is the one that makes the log return maximal.

_Why ?_

When playing games for many times, log return is going to be a sum of log return of each game. Asymptotically overall return is a exponential normal distribution where dev is much smaller than mean.

In realities when return of each game is small, 

E(ln(1 + f * r)) ~ E(f * r - 0.5 * f^2 * r^2)

f_k ~ E(r) / E(r^2) ~ Sharpe / dev

Some numerical examples:
* biased coin, 50.5% up versus 49.5% down, each game return is 1%, dev ~ 1, so bet 1% of capital
* return is 10%, dev is 5%,  f_k = 40, yes you are right, this is leverage of 40.

40 is a big number, it is going to be wiped out when strategy is down 2.5%, i.e 12.5/5 = 2.25 sigma event.
if worrying about tail event, could use half Kelly leverage in reality as rule of thumb. 







