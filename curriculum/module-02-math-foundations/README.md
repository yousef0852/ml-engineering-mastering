# Module 02 — Math Foundations (Weeks 3–4)

> **What this module owns:** the math that ML actually uses. Not a math degree. Not even a year of undergraduate analysis. The narrow band of linear algebra, calculus, and probability that shows up in every model you'll deploy.

---

## Why This (Again, Even If You "Know It")

Most engineers who say "I know linear algebra" can:
- Multiply matrices
- Solve `Ax = b`
- Vaguely recall "eigenvalues are a thing"

What they cannot do:
- Derive PCA from SVD on a whiteboard
- Explain why dropout's expected output equals the deterministic output
- Defend cross-entropy as the right loss using maximum likelihood

This module closes that gap. It's the difference between using ML and being able to defend ML.

---

## Concepts (in learning order)

### Linear algebra (week 3)

#### 1. Vectors and matrices
- Dot product, norm, distance
- Matrix-vector multiplication as transformation
- Rank, nullity, basis
- **Depth target:** explain WHY matrix multiplication is associative but not commutative — geometrically

#### 2. Eigenvalues, eigenvectors, SVD
- What eigenvectors mean physically (directions of stretching)
- SVD as the decomposition that always exists
- PCA derived from SVD
- **Depth target:** implement PCA from scratch using only `numpy.linalg.svd` — verify it matches `sklearn.decomposition.PCA`

#### 3. Matrix calculus essentials
- Gradient of a scalar w.r.t. a vector
- Jacobian matrix
- Chain rule on matrices (this is backprop)
- **Depth target:** derive the gradient of `||Ax - b||^2` w.r.t. `x` by hand

### Calculus (week 3 cont'd)

#### 4. Derivatives at depth
- Single-variable derivatives — recall, don't dwell
- Partial derivatives, gradient, directional derivative
- Chain rule (the actual mechanic of backprop)
- **Depth target:** derive backprop on a 2-layer net by hand, no library

#### 5. Optimization basics
- Convexity — what it guarantees
- Saddle points (more common than local minima in high dimensions)
- Lipschitz continuity — why it matters for gradient methods
- **Depth target:** explain why deep learning works despite non-convex loss landscapes

### Probability and statistics (week 4)

#### 6. Probability fundamentals
- Conditional, joint, marginal
- Bayes' theorem (be able to derive, not memorize)
- Common distributions: Bernoulli, Categorical, Normal, Poisson
- Expected value, variance, covariance
- **Depth target:** given a real ML problem, choose the right likelihood function

#### 7. Maximum Likelihood Estimation
- The principle: pick parameters that make observed data most likely
- MLE for Gaussian (mean = sample mean, variance = sample variance)
- MLE for Bernoulli (parameter = sample proportion)
- **Why this matters:** cross-entropy IS negative log-likelihood for categorical
- **Depth target:** derive cross-entropy from MLE on a multi-class problem

#### 8. Information theory (the underrated part)
- Entropy: how surprising a distribution is
- Cross-entropy: how surprising distribution P is to model Q
- KL divergence: how much Q differs from P
- Mutual information: how much X tells you about Y
- **Why this matters:** every loss function in deep learning either IS one of these or relates to one
- **Depth target:** explain why minimizing cross-entropy = minimizing KL between data and model

#### 9. Statistical hypothesis testing for ML
- Paired t-test on cross-validation folds
- McNemar's test for paired classifier comparison
- Bootstrap confidence intervals
- Multiple-comparison correction (Bonferroni)
- **Depth target:** given two model accuracies on the same test set, decide if the difference is significant

#### 10. Bayesian thinking (lite, for now)
- Prior, likelihood, posterior
- Beta-Binomial conjugacy (the simplest case)
- Why Bayesian is useful: uncertainty estimates, calibration
- **Depth target:** explain when you'd reach for a Bayesian approach over MLE

---

## Curated Resources

### Primary (linear algebra)
**[Mathematics for Machine Learning — Deisenroth, Faisal, Ong](https://mml-book.github.io/)** — free PDF, the best ML-math book. Read Part I (Linear Algebra) Ch 2, 3, 4 — selectively.

### Primary (calculus + optimization)
**[Goodfellow Deep Learning Book — Ch 4 (Numerical Computation), Ch 8 (Optimization)](https://www.deeplearningbook.org/)** — free online.

### Primary (probability)
**[Mathematics for Machine Learning — Part II (Probability)](https://mml-book.github.io/)** — same book, different chapters.

### Information theory deep-dive
**[Goodfellow Deep Learning Book — Ch 3.13 (Information Theory)](https://www.deeplearningbook.org/contents/prob.html)** — single best free explanation of entropy/KL/MI for ML.

### Visual intuition
**[3Blue1Brown — Essence of Linear Algebra](https://www.youtube.com/playlist?list=PLZHQObOWTQDPD3MizzM2xVFitgF8hE_ab)** — watch once, take no notes. Pure intuition.
**[3Blue1Brown — Essence of Calculus](https://www.youtube.com/playlist?list=PLZHQObOWTQDMsr9K-rj53DwVRMYO3t5Yr)** — same.

### Skip
- A 4-hour Khan Academy linear algebra series — too slow, too unfocused
- Strang's lectures — beautiful but wrong scope (full algebra course)
- Any "math for ML in 1 day" video — the entire premise is wrong

---

## Real Challenges

### Challenge 1 — PCA from scratch
- **Task:** implement PCA using only `numpy` (no sklearn). Apply to MNIST.
- **Constraints:** result must match sklearn's PCA output (within numerical tolerance). Reproduce 95% variance with the right number of components.
- **Deliverable:** a Jupyter notebook + a pure-Python `pca.py` module + tests

### Challenge 2 — Backprop from scratch
- **Task:** implement a 2-layer MLP forward + backward pass in pure NumPy. Train on MNIST. Achieve ≥ 95% test accuracy.
- **Constraints:** no PyTorch, no TensorFlow, no autograd. Hand-derive the gradients in a markdown file.
- **Deliverable:** a script + a derivation document + a notebook with loss curve

### Challenge 3 — Information-theoretic feature ranking
- **Task:** given a tabular dataset, rank features by mutual information with the target.
- **Constraints:** implement MI for both discrete-discrete and continuous-discrete pairs from scratch. Compare against `sklearn.feature_selection.mutual_info_classif`.
- **Deliverable:** a small library + benchmark + write-up

### Challenge 4 — Statistical comparison
- **Task:** train two classifiers on the same dataset. Determine if the accuracy difference is statistically significant.
- **Constraints:** use a paired t-test on 10-fold CV results AND McNemar's test on the held-out test set. Report both.
- **Deliverable:** a notebook with full methodology + interpretation

### Challenge 5 — Cross-entropy derivation
- **Task:** in a single document, derive cross-entropy for binary and multi-class classification starting from MLE.
- **Constraints:** every step explicit. No "and therefore."
- **Deliverable:** a 2-page PDF or markdown — turn it into a blog post

---

## Microsoft Cert Mapping

This module aligns with **Course 2: Mathematics and Statistics for AI/ML** in the Microsoft Azure AI & ML Engineering Professional Certificate. Run it in parallel — that course's exercises are lighter; this module is the depth.

---

## Definition of Done

- [ ] All 10 concepts understood (defensible on a whiteboard)
- [ ] At least 2 Real Challenges completed and pushed
- [ ] One blog post published: "Why Cross-Entropy Is The Right Loss (Derived From MLE)"
- [ ] Microsoft Course 2 completed
- [ ] Module 02 row checked off in `progress.md`

---

## Anti-Patterns

- Reading 3 textbooks in parallel — pick one, finish
- Watching 3Blue1Brown without doing the exercises — beautiful but unverified intuition
- Skipping the derivations because "I'll just use the library" — the senior interview tests this exact gap
- Spending 4 weeks here — 2 weeks is enough if you do the work; more means you're avoiding next module

---

## What This Module Replaces

- The senior-MLE interview moment where the whiteboard math freezes you
- The "Adam vs SGD why Adam" question you can't currently answer
- The reviewer comment "why is this loss appropriate" you currently hand-wave
