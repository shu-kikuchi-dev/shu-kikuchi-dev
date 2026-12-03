## Who Am I
I am a 5 grades KOSEN student.

## Current Project
I am currently focusing on my graduation research. The title is "シンボリック回帰を用いたモータ個体ごとの軽量非線形摩擦モデルの同定と安定性検証 - Detecting light-weight non-linear frictional surrogate models and stabilities proof for each motor with Symbolic Regression". 

Abstract: 
While latest dynamic robots evolving, there are still some significant problems, point to be improved existing. One of that is the problem about friction compensation of actuators. Since friction is a complex non-linear phenomenon, it should be very heavy with computational cost, if we try model based compensation.
So these day's dynamics robots have been adopted a aproach that supressing a friction, rather than compensation it with software ingenuities. But to solve frictional problem with hardware design, it should be complex, expensive or bulky.
One of the wide used method to supress friction is QDD. QDD uses low gear ratio not to generate massive friction. However, friction problem still remains with QDD.
In this research, we are proposing new way of model based friction compensation in light weight with computers, using Symbolic Regression. Since Symbolic Regression find non-trivial, fully interpretable equation with a dataset, we propose a new pipeline that searching a optimal friction model per motor that represents the specific parametered LuGre model's behavior within a limitation of computational cost in high accuracy. More to say, this interpretable characteristic allows us to use typical control theory's laws directly in contrast to black-box neural network model.
And we ve tested that gained frictional model with 4 points. Pure tribologycal tracking performance(pre-sliding, frictional lag, rate dependency, stick-slip) simulation, 1-DOF motor anticipated feedback controller's compensation performance simulation with critical noises, computational cost comparing with LuGre, model's SPR prrof with KYP lemma.
The discovered sorrogate model reproduces all four tribologycal phenomena, matches the LuGre observer in 1-DOF noisy tracking, cuts execution cost by []%, and satisfies SPR stability. This result demonstrates the pipeline's feasibility and justifies experimental validation on real actuators.


## Contacts
- **Email:** shu.kikuchi.dev@gmail.com(mailto:shu.kikuchi.dev@gmail.com)
- **Github:** [@shu-kikuchi-dev](https://github.com/shu-kikuchi-dev)
