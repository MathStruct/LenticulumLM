#derivation #example #design

> A noisy token can hide the clean letter that connects its neighbours. Even exact noisy
> windows then lose information when assembled. The loss is measurable before training,
> and messages over clean tokens give a reference answer for L7.

> Sources: original to this vault (token examples and derivations), [[sequence]] §1, Du et al., *Reduce, Reuse, Recycle: Compositional Generation with Energy-Based Diffusion Models and MCMC*, ICML 2023, equations (11) and (12) and §4.1 (sampling). code: `sequence.jl`
>
> Bibliography: [[Bibliography#^du2023reduce|Du et al. 2023]]
>
> Lenticulum (vault): [product](https://mathstruct.org/Lenticulum.jl/lib/VariationalDiffusion.jl/product) §3–5

## 1. A missing middle letter

Let a clean string be `aaa` or `bbb` with equal probabilities. Hide the middle letter
and leave the ends visible. In the true distribution, given that mask pattern, the ends
always agree. Assemble the two observed bigram tables by dividing their product by the
observed middle marginal. Each table sees one fair letter next to a mask. Their product
gives all four pairs probability $1/4$. Given a left `a`, the assembled prediction for a
right `a` is $1/2$ instead of $1$.

The separator was correct. It recorded everything about the mask and nothing about
the letter underneath. A message on that clean letter would carry the left observation
all the way to the right.

## 2. Exactly what the product loses

Write $X$ for the clean tokens and $Y$ for independent corruptions conditional on $X$.
At a fixed noise level let $p$ be the true law of $Y$. Compose its exact windows of
width $n=r+1$ with their matching overlap marginals. Cancelling denominators gives

$$
q(y)=p(y_{1:r})\prod_{i=r+1}^L p(y_i\mid y_{i-r:i-1}).
$$

This normalises by summing from the right. Use arbitrary normalised conditionals on
zero-mass contexts, which the assembled chain never reaches. The chain rule for $p$
now gives, in bits,

$$
D_{\mathrm{KL}}(p\Vert q)
=\sum_{i=r+1}^L
\mathbb E_p\log_2\frac{p(Y_i\mid Y_{1:i-1})}{p(Y_i\mid Y_{i-r:i-1})}
=\sum_{i=r+1}^L I_p(Y_i;Y_{1:i-r-1}\mid Y_{i-r:i-1}).
$$

The first term is zero. For three tokens and bigrams only $I(Y_1;Y_3\mid Y_2)$ remains.
Each term is precisely the prediction gain in [[What Must Cross a Token Boundary]] §1,
now on **corrupted** text. The formula also holds for densities when the integrals exist.
It needs compatible windows. Independently trained windows and separators may violate
that assumption.

For the repeated fair letter, mask each position independently with probability $h$.
The ends share one bit exactly when both are visible and the middle is masked. Hence
the three-token loss is $h(1-h)^2$ bits. It peaks at $h=1/3$ with $4/27$ bits and
vanishes at either extreme. Full masking destroys the signal as well as the discrepancy.

For a longer bigram chain the contribution at $i\ge 3$ is

$$
(1-h)h(1-h^{i-2}).
$$

The current letter must be visible, its predecessor hidden and at least one earlier
letter visible. Thus for fixed $0<h<1$ the loss per token tends to $h(1-h)$ bits.
This linear growth of joint KL in one example says little about a single marginal.
Every unconditional one-token marginal here is exact.

## 3. The continuous version

For the same clean source let $f_a,f_b$ be the densities of the noisy one-hot codes
for the two letters. Given the middle observation $y_2$, write
$w=f_a(y_2)/(f_a(y_2)+f_b(y_2))$. The true law mixes two products with this common
weight. The assembled law multiplies two mixtures. Subtraction gives

$$
p(y_1,y_3\mid y_2)-q(y_1,y_3\mid y_2)
=w(1-w)\,[f_a(y_1)-f_b(y_1)]\,[f_a(y_3)-f_b(y_3)].
$$

With isotropic Gaussian noise and $y_2$ halfway between the means, $w=1/2$.
Two observations favouring the same letter get too little joint density under $q$.
An exactly revealed clean middle token would make the discrepancy zero. A continuous
clamp at a code still admits the other letter under a Gaussian of positive width.

For a general clean bigram chain with initial law $\pi$, transitions $T$ and emissions
$Y_i=\alpha e_{X_i}+\sigma\epsilon_i$ with independent standard Gaussian noise and
$\sigma>0$, write $f_b$ for the emission density given token $b$. Start with
$F_1(b)=\pi_b f_b(y_1)$ and $G_L(b)=1$. Pass messages on the clean alphabet,

$$
F_i(b)=f_b(y_i)\sum_a F_{i-1}(a)T_{ab},\qquad
G_i(a)=\sum_b T_{ab} f_b(y_{i+1})G_{i+1}(b).
$$

Normalising $F_i(b)G_i(b)$ over $b$ gives the posterior vector $\gamma_i$.
Differentiating the finite Gaussian sum gives the joint score,

$$
\nabla_{y_i}\log p(y)=\frac{\alpha\gamma_i-y_i}{\sigma^2}.
$$

Indeed each component contributes its own score weighted by its posterior probability.
Rescale messages to avoid underflow. For a known clean token restrict the corresponding
sum to that symbol. For width $n$ carry a joint table over $n-1$ clean tokens, giving
$O(LV^n)$ arithmetic for dense transitions. Separate single-token marginals can lose
correlations inside that table.

The width $s$ in `window_relation` already smooths the code. If the forward step scales
that Gaussian by $\alpha$ and adds independent noise of variance $\tau^2$, use
$\sigma^2=\alpha^2s^2+\tau^2$. The formula tests the score at one level. The integrated
field, its stable roots and their Laplace weights in [[sequence]] are separate objects.

### A fourth token changes the second score

Take $T$ from [[sequence]] §3, $\pi=(0.38,0.34,0.28)$, $\alpha=1$ and $\sigma=0.5$.
Observe $e_a,(e_a+e_b)/2,e_b$, then append $e_c$. The middle posterior changes.

| observations | $P(X_2=a\mid y)$ | $P(X_2=b\mid y)$ | $P(X_2=c\mid y)$ |
|---|---|---|---|
| first three | 0.540463 | 0.450309 | 0.009228 |
| all four | 0.535250 | 0.455340 | 0.009410 |

To reproduce the check, weight each of the $3^L$ strings by its chain probability times
$\exp(-\sum_i\lVert y_i-e_{x_i}\rVert^2/(2\sigma^2))$. Sum by second letter and
normalise. In a Float64 check, central differences of the log total weight with step
$10^{-5}$ agreed with the message score to within $10^{-8}$ in every coordinate.
This checks the equations independently of the Julia solver.

The assembled bigram score at position two **cannot change** on appending the fourth
observation. The extra log density term $\log p(y_4\mid y_3)$ has zero derivative
with respect to $y_2$. This gives a test of the field at fixed observations, even
though re-solving for free positions could propagate changes through the chain.

## 4. A comparison for L2 and L5

1. On the three-symbol chain in [[sequence]] §3, enumerate the clean strings for lengths
   three and four. Check the message posterior and score against this sum at the same
   observations. Include a midpoint and a near-code observation.
2. Replace the joint score with the sum of exact window scores minus overlap scores.
   Measure the root mean square difference per coordinate on draws from $p$ across
   noise levels. This isolates assembly. Repeat with learned scores to measure the
   additional change. Also check that adjacent windows agree on their overlap.
3. Separately report conditional token errors for the three query directions. Compare
   enumeration with root decoding, recording missing modes and the effect of the weights.
   A score discrepancy alone does not determine the error of a decoded answer.

An MCMC step targeting $q$ can improve sampling from $q$. Even perfect equilibration
there leaves the discrepancy above at that level. An annealed sampler can still aim
for a common clean endpoint, as in Du et al. This is a different question from whether
the intermediate score is correct or whether a root has the right probability mass.

Related: [[Open Problems in Assembling Language Models]], [[How a Diffusion Language Model Generates]], [[tokens]]
