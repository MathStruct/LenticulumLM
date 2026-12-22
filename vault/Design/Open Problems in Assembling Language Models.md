#open-problem

> The roadmap of LenticulumLM: every step from a closed-form $n$-gram chain to a language model
> assembled from learned implicit relations, with its status and its evidence. One step is
> done; the others are open, and some of them are open in Lenticulum as well.

> Sources: original to this vault (analysis); code: `tokens.jl`, `sequence.jl`
>
> Lenticulum (vault): [Open Problems in Implicit Diffusion Learning](https://mathstruct.org/Lenticulum.jl/Families/Diffusion/Open-Problems-in-Implicit-Diffusion-Learning) · [Language Models](https://mathstruct.org/Lenticulum.jl/Applications/Language-Models) · [product](https://mathstruct.org/Lenticulum.jl/lib/VariationalDiffusion.jl/product)

### L1. A language model assembled from relations — **done (closed form)**

`sequence_relation` joins window relations with separators; with the closed-form windows of a
bigram chain, every query direction is answered to within $10^{-4}$ of the closed form, and every
completion is found ([[sequence]] §3). Without separators the error is 0.01 to 0.06 and grows
with the number of inner positions.

### L2. Learned windows — **open (next)**

Train an energy network on the windows of a small corpus (characters of a text, $V \approx 30$,
$n = 3$ to $5$), use it as the window relation, and measure the assembled model against the corpus's
empirical $n$-gram statistics: per-query marginals, the smoothing bias, and how it adds up along
the sequence. The separators need the window's marginal on the overlap, which is either a second
learned relation or the window queried with its other positions free.

### L3. A discrete implicit learner — **open**

Masked discrete diffusion (D3PM, MDLM, LLaDA) models language better than continuous codes, but
has no continuous state to find roots in. A discrete learner would answer a query by a fixed
point of the denoiser's per-position categorical predictions, with clamps on the known tokens.
What replaces the Jacobian, the Laplace weight and the adjoint there is open.

### L4. Vocabulary scale — **open**

One-hot codes give a position $V$ coordinates, so a query with $u$ free positions has $uV$
unknowns. For a real vocabulary this needs low-dimensional learned embeddings (Diffusion-LM) with
a decoding step, or the discrete learner of L3.

### L5. Messages instead of joint answers — **open**

`token_marginals` enumerates all $V^u$ completions. Belief propagation on the chain of windows,
with joint categorical messages over the $n-1$ tokens of each overlap, costs $O(L V^n)$
for dense tables. Passing one marginal per token generally loses dependence. How to obtain
these messages from a learned continuous window remains open.

#### L5a. A reference calculation before training (open)

Use the chain in [[sequence]] §3. Compare clean-token messages against enumeration for
all three query directions, then add noisy observations and compare scores as in
[[What Smoothing Does to a Token Chain]] §4. Record the largest discrepancy and runtime.
This can run before L2 and supplies its control.

### L6. Long-range structure (open)

Measure the predictive value of the prefix beyond the last $n-1$ tokens.
[[What Must Cross a Token Boundary]] separates distance from the information required
at a boundary. Which links to infer from text is open.

#### L6a. A categorical baseline independent of L2 (open)

Compare the local chain, a shared regime and aligned pairs on the three sources in
[[What Must Cross a Token Boundary]] §4. Verify the known tables first, then fit the regime
model. Report both joint and single-letter scores before moving to held-out documents.

### L7. Composition of learned relations at $t > 0$ (open, shared with Lenticulum)

[[What Smoothing Does to a Token Chain]] derives the exact joint KL loss for compatible
noisy windows. Use L5a to separate composition error from fitting and decoding errors in
L2. Check overlap consistency before applying the identity. How these errors affect
long-text queries remains open.

### L8. Distilling a pretrained model — **moonshot**

Dissect a small open-weight language model into a graph of language diffusion relations, with
embeddings only at the input and output. It depends on L3 to L6.

### L9. Incremental next-token prediction — **an idea**

Grow the graph a token at a time, as iSAM grows its graph a measurement at a time, and denoise the
positions ahead by a proximal solve whose noise level rises with a position's recency (the past
clean, the future noisy), warm-started from the previous solution. Precedents (AR-Diffusion,
Rolling Diffusion, Diffusion Forcing) establish the schedule for single networks. Open: whether the
window relations must be trained with it, how many tokens can be in flight, and what an append
costs. Depends on L2, and on L6 for revising the past's reading. See [[Incremental Next-Token Prediction]].

## Summary

| | step | status |
|---|---|---|
| L1 | assembly from relations | done, closed form: exact in every query direction |
| L2 | learned windows | open, next |
| L3 | discrete implicit learner | open |
| L4 | vocabulary scale | open |
| L5 | messages instead of joint answers | open |
| L5a | clean-token message and score reference | open, before L2 |
| L6 | long-range structure | open |
| L6a | regimes and aligned copies | open, independent of L2 |
| L7 | composition at $t > 0$ | open, shared with Lenticulum |
| L8 | distillation | moonshot |
| L9 | incremental next-token prediction | an idea ([[Incremental Next-Token Prediction]]) |

Related: [[Assembling a Language Model from Implicit Learners]], [[sequence]], [[tokens]]
