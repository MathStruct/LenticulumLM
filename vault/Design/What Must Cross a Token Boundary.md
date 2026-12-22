#design #derivation #example

> Two texts can have identical short windows and require opposite predictions. A copy task
> measures how much information must cross a boundary. A second task asks whether a small
> shared variable can carry it. These are proposed controls for L6.

> Sources: original to this vault (analysis and proposed experiments), building on [[Assembling a Language Model from Implicit Learners]] §3 and [[sequence]] §1.
>
> Lenticulum (vault): [Hierarchical Models](https://mathstruct.org/Lenticulum.jl/Structure-and-Regimes/Hierarchical-Models) · [Loopy Message Passing](https://mathstruct.org/Lenticulum.jl/Gaussian-Graphs/Loopy-Message-Passing)
>
> Theory (CT-ML wiki): [Bayesian Inversion](https://mathstruct.org/CategoryTheory-ML-Wiki/Bayesian-Inversion)

## 1. What a window forgets

Compare `a . . . a` with `b . . . b`. Pick the first letter uniformly and copy it at
the end. Now change the rule to always write the other letter. Every contiguous window
of up to four positions has exactly the same distribution under the two rules. Even a
perfect fit to all those windows leaves the choice of rule open.

A bigram chain can still have correlations at arbitrary distances. For instance, a chain
that always repeats its last symbol remembers its first symbol forever. The restriction
is conditional. Write $r=n-1$, let $B$ be the last $r$ tokens before a target $Y$, and
let $A$ be the earlier prefix. In a positive chain of width $n$, fixing $B$ separates
$A$ from $Y$. The factors on the left cancel when normalising the prediction on the right.

For the true text law $P$, the best possible gain in expected log loss from seeing $A$
as well as $B$, in bits per target, is

$$
\mathbb E_P \log_2 \frac{P(Y\mid A,B)}{P(Y\mid B)}
= H_P(Y\mid B)-H_P(Y\mid A,B)
= I_P(Y;A\mid B).
$$

Each optimum uses the true conditional because any other prediction adds an expected
conditional KL divergence. In the copy example the gain is one bit. With an independent
fair last letter it is zero. On a corpus the gain between two fitted predictors also
includes their different estimation errors.

## 2. Distance and capacity are separate questions

Put $m$ independent fair letters in a block $A$, follow it with a fixed delimiter run $B$
of length at least $r$, then copy the entire block into $C$. Suppose a categorical summary
$U$ with $K$ states carries all dependence across the gap, so $A$ and $C$ are independent
given $(B,U)$. By expanding $I(A;C,U\mid B)$ in both orders,

$$
m = I(A;C\mid B) \le I(A;U\mid B) \le H(U\mid B) \le \log_2 K .
$$

Thus exact copying through that single separator requires $K\ge 2^m$, even across a
short gap. A shared binary variable suffices at any distance if the whole block instead
repeats one fair letter. The bound concerns the generative joint law. It says nothing
about the bit capacity of an unrestricted real vector or a model with extra paths.

A different wiring gives each pair $(A_j,C_j)$ its own equality factor. With independent
uniform priors on the left this represents all $2^m$ strings using $m$ disjoint pairs.
Each message simply passes the belief on its partner. Adding local text factors can
create loops, so this cheap calculation need not survive the change.

## 3. A first learner without diffusion

Give a segment a latent regime $U$ with prior $\pi$. Conditional on $U=k$, generate the
letters independently with position-specific tables $e_{ik}(a)$. For observed positions
$O$ and a free position $j$,

$$
w_k=\pi_k\prod_{i\in O}e_{ik}(x_i),\qquad
P(X_j=a\mid x_O)=\frac{\sum_k w_k e_{jk}(a)}{\sum_k w_k}.
$$

The same calculation answers continuation, backward prediction and infilling whenever
the evidence has positive mass. With two equally likely regimes and a probability $0.9$
of emitting the regime's letter at either endpoint, observing one letter makes the other
match with probability $0.9^2+0.1^2=0.82$. Uninformative filler cancels. Two free ends
each look uniform, yet sampling them independently would give only $0.5$ agreement.
Draw the regime once for both, or condition again after the first draw.

Start with known tables. Then fit them to complete strings by expectation maximisation.
Normalise the weights above for each training string using all positions. Average those
responsibilities for the new prior and use them as weights in each position's symbol
counts, normalised within each regime. Restart empty regimes and compare several seeds.
A good joint likelihood alone does not establish that the fitted components have a
linguistic interpretation.

## 4. What to test

| source | vary | diagnostic |
|---|---|---|
| independent ends | gap length | a spurious gain from the prefix |
| noisy shared letter | gap length and emission noise | recovery of the $0.82$ conditional at the setting above |
| copied block | $m$ at fixed gap, then gap at fixed $m$ | loss from a small separator versus explicit pair links |

Compare a local chain, the regime model and the paired model on the same strings. Give
the paired model the alignment and label that advantage. Hold out entire strings and
report bits per queried letter in each direction, joint block log loss, parameter count
and inference time. Check small cases by enumeration. Keep impossible evidence separate
from a wrong prediction on possible evidence.

For text, split by document before making windows. On held-out repeated names, keep
the local suffix fixed and replace the remote mention with a different name of the same
token length. Measure the change in log odds between the two names, alongside accuracy
on untouched text. This probes sensitivity. The edited text may itself be implausible.
If the gain disappears with an intact prefix as the gap grows, test explicit links before
increasing the capacity of every local learner.

Related: [[Open Problems in Assembling Language Models]], [[What Smoothing Does to a Token Chain]], [[Incremental Next-Token Prediction]]
