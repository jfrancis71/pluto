# Markov Chains

$$
T_{ij} = p(x'=i|x=j)
$$

So:

$$
p' = T.p
$$

eg where

$$
p = \begin{bmatrix} 0.8 \\ 0.15 \\ 0.05 \end{bmatrix}
$$

There is an equilibrium probability distribution $\pi$ and $p_0$ is any initial probability distribution:

$$
\pi = T^\infty p_0
$$

I have assumed irreducibility, ie every state reachable from any other state. See p. 373 by MacKay.

Note:

$$
T.\pi = \pi
$$

So $\pi$ is an eigenvector of T. You may need to scale $\pi$ so it is a valid probability distribution.

Markov Chain may (or may not) have the property of time reversibility. You have a sample of 2 sequential states. Can you tell if they were sampled in order or in reverse order? If you cannot tell this chain is a time reversible chain.

Counterexample: A rotating system, eg clock, spinning object. This is not time reversible.

Time Reversible:

$$
p([x_1, x_2]) = p([x_2, x_1])
$$

or

$$
p(X_1 = x_1, X_2 = x_2) = p(X_1 = x_2, X_2 = x_1) \forall x_1, x_2
$$

or:

$$
\pi(X_1=x_1) p(X_2=x_2|X_1=x_1) = \pi(X_1=x_2) p(X_2=x_1|X_1=x_2)
$$

I am using $\pi$ as I am assuming observation is in equilibrium.

This is called Detailed Balance.

Note we are not assuming transition $x_1 \rightarrow x_2$ is as likely as $x_2 \rightarrow x_1$

## References

David MacKay, Information Theory Inference and Learning Algorithms

Gilbert Strang, Linear Algebra, p. 431
