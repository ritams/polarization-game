Design an attention game.


topics with two stances:


pro and against.

<!-- 2 x 2 table of pro and against with payoffs -->

P: pro
A: against

|           | Pro        | Against    |
| :-------- | :------------ | :------------ |
| **Pro**    | (1, 1) | (10, 10) |
| **Against** | (10, 10) | (1, 1) |



randomly copy strategy based on expected payoff

>the game should be designed such that the steady state solution is polarized

>so the payoff needs to be tied to the fraction of pro stance and against stance, 


if the fraction of pro stance is greater than 0.5, then the payoff of pro stance is less then than payoff of against.

f_pro, f_against = 1 - f_pro

payoff_pro = 10 * (1 - f_pro)
payoff_against = 10 * (1 - f_against)



## Let's be more realistic:


- your pay off is engagement

Consider a contoversial topic.

- Social insights: radical views get more engagement.

- if you are pro, and most people are pro, then you get less engagement.
- if you are against, and most people are against, then you get less engagement.
- if you are pro, and most people are against, then you get more engagement.
- if you are against, and most people are pro, then you get more engagement.

well now let's formalize this.



The attention game is a game where you get attention based on your stance.

P: pro
A: against

|           | Pro        | Against    |
| :-------- | :------------ | :------------ |
| **Pro**    | (1, 1) | (10, 10) |
| **Against** | (10, 10) | (1, 1) |






