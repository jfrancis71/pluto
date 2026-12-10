# Control Variates

Suppose we wish to calculate:

$$
E_{x \sim p(x)}[f(x)]
$$

where $x_i \sim p(x)$

We can do a sample estimate:

$$
\approx \frac{1}{N} \sum_{i=1}^N f(x_i)
$$

Can we do better?

Suppose we have a function h(x) such that $h(x) \approx f(x)$ (in some sense) and we can easily calculate:

$$
H = E_{x \sim p(x)}[h(x)]
$$

then:

$$
E_{x \sim p(x)}[f(x)] =  E_{x \sim p(x)}[f(x)-h(x)] + H
$$

Our estimator is:

$$
F = \left( \frac{1}{N} \sum_{i=1}^N f(x_i) - h(x_i) \right) + H
$$

$$
Var[F] = \frac{1}{N} Var_{x \sim p(x)}[f(x)-h(x)]
$$

Note from Wikipedia Variance article:

$$
Var[a.X - b.Y] = a^2 Var[X] + b^2 Var[Y]  - 2.a.b.Cov[X,Y]
$$

So:

$$
Var[F] = \frac{1}{N} \left( Var[f(x)] + Var[h(x)] - 2.Cov[f(x),h(x)] \right)
$$

So presumably if:

$$
Cov[f(x),h(x)] > \frac{1}{2} Var[h(x)]
$$

then we have reduced the variance of our estimator.

## References

Wikipedia, Variances

Art Owen, 8.9 Control Variates, chi-var-base.pdf
[https://artowen.su.domains/mc/Ch-var-basic.pdf]
