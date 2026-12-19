# Importance Sampling


We show:

$$
E_{x\sim p(x)}[f(x)] = E_{x\sim q(x)}[\frac{p(x)}{q(x)} f(x)]
$$

From definition:

$$
E_{x\sim p(x)}[f(x)] = \sum_x p(x) f(x)
$$

$$
= \sum_x p(x) \frac{q(x)}{q(x)} f(x)
$$

$$
= E_{x\sim q(x)}[\frac{p(x)}{q(x)} f(x)]
$$

## Sampling Importance Resampling (SIR)

If you represent a probability distribution over a variable by a set of weighted particles, you can convert this into a representation over unweighted particles by considering the weights as probabilities over a categorical distribution and sampling the particles accordingly from this distribution. This is only an approximation, good in the limit of a large number of particles.

p534 Bishop


## References:
p532, equ 11.19, Pattern Recognition and Machine Learning, Christopher Bishop (2006).
