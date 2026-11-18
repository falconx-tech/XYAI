# 🧠 AI2 Weeks 1–5

> **Mission:** Learn the smallest high-value core that gives the biggest
> exam return.
>
> This is **not** a slide-by-slide rewrite. It is a high-yield map of
> the important taught theory from: `W1-Prob`, `W1-MLE+MLL`, `W2-IT`,
> `W3-DT`, `W3-Bounds`, `W4-L1`, `W4-L2`, `W5-L1`, `W5-L2`.
>
> **Tutorials are used only to make the practice questions feel like the
> course level.**
>
> English is intentionally very simple. Academic terms are kept exactly
> where they matter.

------------------------------------------------------------------------

## 🎯 The Brilliant Rule

Use three levels:

- 🔴 **MUST KNOW** — know it without notes.
- 🟠 **UNDERSTAND** — explain it in simple words and recognise when to
  use it.
- ⚪ **LOW PRIORITY / CONTEXT** — read once; do not spend your best
  revision time here.

### The exam habit

For every question, ask:

1.  **What is given?**
2.  **What is unknown?**
3.  **Which concept connects them?**
4.  **What assumption makes the formula valid?**

------------------------------------------------------------------------

# 📊 Master Progress Tracker

| Week | Lecture                     | High-yield target                                             | Done  |
|------|-----------------------------|---------------------------------------------------------------|-------|
| 1    | Probability Foundations     | Bayes, independence, RVs, distributions, expectation/variance | [ ] |
| 1    | Likelihood & Classification | Likelihood, MLE, logistic regression, Naive Bayes             | [ ] |
| 2    | Information Theory          | Entropy, conditional entropy, KL, cross-entropy, MI           | [ ] |
| 3    | Decision Trees              | IG, Gini, recursion, overfitting, MI feature selection        | [ ] |
| 3    | Confidence Bounds           | Test-set bound, exact Binomial idea, Occam, union bound       | [ ] |
| 4    | Bayesian Inference          | Prior, posterior, MAP, full Bayes, regularisation             | [ ] |
| 4    | Bias–Variance               | Bias, variance, MSE, MLE vs MAP                               | [ ] |
| 5    | Bayesian Networks I         | Factorisation, CPTs, d-separation, Markov blanket             | [ ] |
| 5    | Bayesian Networks II        | CPT learning, marginalisation, exact inference                | [ ] |

------------------------------------------------------------------------

# WEEK 1 — Probability Foundations

## 🧭 Big Idea

Probability is the language used when outcomes are uncertain.

The Week 1 chain is:

``` text
Experiment
   ↓
Sample Space Ω
   ↓
Events
   ↓
Probability
   ↓
Conditional Probability
   ↓
Bayes / Independence
   ↓
Random Variables
   ↓
Distributions
   ↓
Expectation & Variance
```

------------------------------------------------------------------------

## 🔴 1. Sample space, event, partition

**Random experiment:** an experiment with an uncertain result.

**Sample space $\Omega$:** all possible outcomes.

**Event:** a subset of $\Omega$.

**Partition:** sets that:

- do not overlap;
- together cover the whole space.

### Why this matters

Bayes’ rule and the Law of Total Probability often split the world into
a **partition of cases**.

### Exam trap

An **event** is not necessarily one outcome. It can contain many
outcomes.

<details>
<summary>
⚡ Quick Recall
</summary>

If a die is rolled:

$$
\Omega=\{1,2,3,4,5,6\}
$$

The event “even” is:

$$
A=\{2,4,6\}
$$

</details>

------------------------------------------------------------------------

## 🔴 2. Probability rules

$$
0\le P(A)\le1
$$

$$
P(\Omega)=1
$$

For disjoint events:

$$
P(A\cup B)=P(A)+P(B)
$$

General addition rule:

$$
P(A\cup B)=P(A)+P(B)-P(A\cap B)
$$

Complement:

$$
P(A^c)=1-P(A)
$$

### Memory

``` text
OR  → union
AND → intersection
NOT → complement
```

------------------------------------------------------------------------

## 🔴 3. Conditional probability

$$
P(A\mid B)=\frac{P(A\cap B)}{P(B)}
$$

### Meaning

We know $B$ happened.

Now ask:

> Inside the smaller world $B$, how likely is $A$?

### Formula symbols

| Symbol       | Meaning                          |
|--------------|----------------------------------|
| $A$          | event we want                    |
| $B$          | information we know              |
| $A\cap B$    | both happen                      |
| $P(A\mid B)$ | probability of A after knowing B |

### Exam trigger

If the question says:

> **given that**, **knowing that**, **conditional on**

think:

$$
P(A\mid B)
$$

------------------------------------------------------------------------

## 🔴 4. Product rule / chain rule

From conditional probability:

$$
P(A\cap B)=P(B)P(A\mid B)
$$

For many events:

$$
P(A_1,\ldots,A_n)
=
P(A_1)
P(A_2\mid A_1)
\cdots
P(A_n\mid A_1,\ldots,A_{n-1})
$$

### Memory

> Joint probability can be broken into conditional pieces.

This idea comes back strongly in **Bayesian Networks**.

------------------------------------------------------------------------

## 🔴 5. Law of Total Probability

If $A_1,\ldots,A_n$ form a partition:

$$
P(B)=\sum_iP(A_i)P(B\mid A_i)
$$

### Mental model

``` text
B can happen through case 1
             through case 2
             through case 3
             ...
Add all routes.
```

------------------------------------------------------------------------

## 🔴 6. Bayes’ Rule

$$
P(B_j\mid A)
=
\frac{P(A\mid B_j)P(B_j)}
{\sum_iP(A\mid B_i)P(B_i)}
$$

Simpler two-event form:

$$
P(B\mid A)
=
\frac{P(A\mid B)P(B)}{P(A)}
$$

### The three words

**Prior**

$$
P(B)
$$

belief before new evidence.

**Likelihood**

$$
P(A\mid B)
$$

how compatible the evidence is with $B$.

**Posterior**

$$
P(B\mid A)
$$

belief after evidence.

### Memory

``` text
Prior + Evidence → Posterior
```

### Exam trap

Do not reverse:

$$
P(A\mid B)
$$

and

$$
P(B\mid A)
$$

They are normally different.

------------------------------------------------------------------------

## 🔴 7. Independence

$A$ and $B$ are independent when knowing one does not change the other.

$$
P(A\cap B)=P(A)P(B)
$$

Equivalent, when defined:

$$
P(A\mid B)=P(A)
$$

### Conditional independence

$$
A\perp B\mid C
$$

means:

> Once $C$ is known, $A$ gives no extra information about $B$.

$$
P(A,B\mid C)=P(A\mid C)P(B\mid C)
$$

### Confusion killer

``` text
Independent:
A tells me nothing about B.

Conditionally independent:
A tells me nothing about B AFTER I know C.
```

------------------------------------------------------------------------

## 🔴 8. Random Variable

A random variable is a **function**:

$$
X:\Omega\rightarrow\mathbb R
$$

It maps an outcome to a number.

Example:

> Toss 3 coins. Let $X=$ number of heads.

Then:

$$
X\in\{0,1,2,3\}
$$

### Exam trap

A random variable is not simply “a random number.”

------------------------------------------------------------------------

## 🔴 9. PMF, PDF, CDF
# • PMF (\(P_{X}\)): حرف M هو مــساواة (=) ومجموع (\(\sum \)) لـ Probability ← احتمال مباشر لذا قيمته: \(0 \le P_X(x) \le 1\).
# • PDF (\(f_{X}\)): حرف D هو دودة التكامل (\(\int \)) لـ Density (كثافة وليست احتمالاً) ← قد تتجاوز 1 ليبقى التكامل 1: \(0 \le f_X(x) < \infty\).
# • CDF (\(F_{X}\)): حرف C هو ســهم التراكم (\(\le \)) بحرف F كبير يجمع الكل ← يبدأ من 0 وينتهي بـ 1: \(0 \le F_X(x) \le 1\).

### PMF — discrete

$$
P_X(x)=P(X=x)
$$

and:

$$
\sum_xP_X(x)=1
$$

### PDF — continuous

$$
P(a\le X\le b)
=
\int_a^b f_X(x)\,dx
$$

A PDF value is a **density**, not a probability at one exact point.

### CDF

$$
F_X(x)=P(X\le x)
$$

Useful:

$$
P(a<X\le b)=F_X(b)-F_X(a)
$$

### 🔥 Exam trap

A **PDF value can be greater than 1**.

The area/integral must give valid probabilities.

------------------------------------------------------------------------

## 🟠 10. Core distributions
• Bernoulli: تجربة واحدة (\(x \in \{0, 1\}\)).
• Binomial: عدد النجاحات في \(n\) محاولة (\(k \in \{0, 1, \dots, n\}\)).
• Geometric: عدد المحاولات حتى أول نجاح (\(k \in \{1, 2, \dots, \infty\}\)).
• Uniform: مستطيل مسطح ارتفاعه \(\frac{1}{b-a}\) (\(a \le x \le b\)).
• Gaussian: جرس مركزه \(\mu \) وعرضه \(\sigma ^{2}\) (\(-\infty < x < \infty\)).

### Bernoulli

One binary trial:

$$
X\sim Bernoulli(p)
$$

$$
P(X=x)=p^x(1-p)^{1-x}
$$

### Binomial

Number of successes in $n$ independent Bernoulli trials:

$$
X\sim Binomial(n,p)
$$

$$
P(X=k)=\binom nkp^k(1-p)^{n-k}
$$

### Geometric

Number of trials until first success:

$$
P(X=k)=(1-p)^{k-1}p
$$

### Uniform

Equal density over an interval:

$$
f_X(x)=\frac1{b-a}
$$

for $a\le x\le b$.

### Gaussian

$$
X\sim N(\mu,\sigma^2)
$$

- $\mu$: centre.
- $\sigma^2$: variance/spread.

------------------------------------------------------------------------

## 🔴 11. Joint, marginal, conditional distributions

Joint PMF:

$$
P_{X,Y}(x,y)=P(X=x,Y=y)
$$

### Marginalisation — discrete

$$
P_X(x)=\sum_yP_{X,Y}(x,y)
$$

### Marginalisation — continuous

$$
f_X(x)=\int f_{X,Y}(x,y)\,dy
$$

### Conditional PMF

$$
P_{X\mid Y}(x\mid y)
=
\frac{P_{X,Y}(x,y)}{P_Y(y)}
$$

### Independence of random variables

$$
P_{X,Y}(x,y)=P_X(x)P_Y(y)
$$

### Memory

> **Unwanted discrete variable? Sum it out.**

This becomes essential in Week 5 exact inference.

------------------------------------------------------------------------

## 🔴 12. Expectation and Variance

Expectation:

$$
E[X]=\sum_xxP_X(x)
$$

Continuous:

$$
E[X]=\int xf_X(x)\,dx
$$

Linearity:

$$
E[aX+bY]=aE[X]+bE[Y]
$$

Variance:

$$
Var(X)=E[(X-E[X])^2]
$$

Equivalent:

$$
Var(X)=E[X^2]-(E[X])^2
$$

Properties:

$$
Var(cX)=c^2Var(X)
$$

$$
Var(X+c)=Var(X)
$$

If $X,Y$ are independent:

$$
Var(X+Y)=Var(X)+Var(Y)
$$

For Bernoulli:

$$
E[X]=\theta
$$

$$
Var(X)=\theta(1-\theta)
$$

Standard deviation:

$$
\sigma=\sqrt{Var(X)}
$$

### Memory

``` text
Expectation = centre
Variance    = spread
```

------------------------------------------------------------------------

## 🚨 Week 1 Lecture 1 — Exam Traps

- Conditional probability is **not** the same as joint probability.
- $P(A\mid B)\neq P(B\mid A)$ in general.
- Independence must be proved using a valid independence condition.
- PMF = discrete; PDF = continuous.
- A density can exceed 1.
- Marginalisation means **sum/integrate unwanted variables**.
- Variance scales with $c^2$, not $c$.

------------------------------------------------------------------------

## 🧪 Week 1 Lecture 1 — Exam Check

1.  Explain event vs random variable.
2.  State conditional probability and product rule.
3.  Explain Bayes’ rule using prior, likelihood, posterior.
4.  What is the difference between independence and conditional
    independence?
5.  PMF vs PDF vs CDF?
6.  What does marginalisation do?
7.  State $E[X]$ and $Var(X)$ for Bernoulli.
8.  If $Var(X)=4$, what is $Var(3X+10)$?

<details>
<summary>
✅ Answers
</summary>

1.  Event = subset of outcomes. Random variable = function mapping
    outcomes to numbers.
2.  $P(A|B)=P(A\cap B)/P(B)$, and $P(A\cap B)=P(B)P(A|B)$.
3.  Prior = before evidence; likelihood = evidence under a hypothesis;
    posterior = updated belief.
4.  Independence holds directly; conditional independence holds after
    some information is known.
5.  PMF for discrete probabilities; PDF for continuous density; CDF
    gives $P(X\le x)$.
6.  Removes an unwanted variable by summing/integrating over it.
7.  $E[X]=\theta$, $Var(X)=\theta(1-\theta)$.
8.  $Var(3X+10)=3^2Var(X)=36$.

</details>

------------------------------------------------------------------------

# WEEK 1 — Likelihood, MLE & Probabilistic Classification

## 🧭 Big Idea

Probability builds a model.

Likelihood turns the same model around and asks:

> Which parameter best explains the data I actually observed?

------------------------------------------------------------------------

## 🔴 1. Probability vs Likelihood

Suppose:

$$
P(x\mid\theta)
$$

### Probability view

Fix $\theta$.

Ask which data $x$ may happen.

### Likelihood view

Fix observed data $x$.

Vary $\theta$:

$$
L(\theta\mid x)=P(x\mid\theta)
$$

### Memory

``` text
Probability: θ fixed, data move.
Likelihood:  data fixed, θ moves.
```

### 🔥 Important trap

For a **continuous** model:

$$
L(\theta\mid x)=f_X(x;\theta)
$$

This is based on a density.

Do **not** assume every likelihood value must be between 0 and 1.

------------------------------------------------------------------------

## 🔴 2. i.i.d. data

i.i.d. means:

- independent;
- identically distributed.

For independent observations:

$$
P(x_1,\ldots,x_n\mid\theta)
=
\prod_{i=1}^nP(x_i\mid\theta)
$$

For Bernoulli data with $S$ successes:

$$
L(\theta)=\theta^S(1-\theta)^{n-S}
$$

------------------------------------------------------------------------

## 🔴 3. Maximum Likelihood Estimation — MLE

$$
\hat\theta_{MLE}
=
\arg\max_\theta L(\theta\mid x)
$$

Meaning:

> Choose the parameter that makes the observed data most likely under
> the model.

For Bernoulli:

$$
\hat\theta_{MLE}=\frac Sn
$$

### Exam trigger

If the question says:

> “find the parameter that best explains the observed data”

think **MLE**.

------------------------------------------------------------------------

## 🔴 4. Log-likelihood / Negative Log-Likelihood

Because log is strictly increasing:

$$
\arg\max_\theta L(\theta)
=
\arg\max_\theta\log L(\theta)
$$

Products become sums:

$$
\log L(\theta)
=
\sum_i\log P(x_i\mid\theta)
$$

We often minimise:

$$
J(\theta)=-\log L(\theta)
$$

### Why?

- easier maths;
- products become sums;
- safer numerically.

### Exam trap

``` text
Maximise likelihood
= Maximise log-likelihood
= Minimise negative log-likelihood
```

------------------------------------------------------------------------

## 🟠 5. MLE as optimisation

Three routes in the lecture:

1.  closed form;
2.  numerical search;
3.  optimisation algorithm.

Gradient descent:

$$
\theta_{t+1}
=
\theta_t-\eta\nabla_\theta J(\theta_t)
$$

- $\eta$: learning rate.
- $\nabla J$: gradient.

First-order stationary condition:

$$
\nabla g(w^*)=0
$$

But a stationary point can be:

- minimum;
- maximum;
- saddle point.

------------------------------------------------------------------------

# 🔴 6. Logistic Regression — the probabilistic meaning

For binary target:

$$
Y\in\{0,1\}
$$

Logistic regression models:

$$
P(Y=1\mid x)=\sigma(\theta^Tx)
$$

where:

$$
\sigma(z)=\frac1{1+e^{-z}}
$$

### The hidden idea

$$
\theta^Tx
$$

is **not** a probability.

It is the **log-odds**:

$$
\log\frac p{1-p}=\theta^Tx
$$

The sigmoid converts log-odds into a probability.

### Memory

``` text
linear score θᵀx
      ↓ sigmoid
probability
```

------------------------------------------------------------------------

## 🔴 7. Logistic Regression likelihood and loss

For one label:

$$
P(y_i\mid x_i;\theta)
=
p_i^{y_i}(1-p_i)^{1-y_i}
$$

where:

$$
p_i=\sigma(\theta^Tx_i)
$$

All data:

$$
L(\theta\mid D)
=
\prod_i
p_i^{y_i}(1-p_i)^{1-y_i}
$$

Negative log-likelihood:

$$
J(\theta)
=
-\sum_i
\left[
y_i\log p_i+(1-y_i)\log(1-p_i)
\right]
$$

### Huge connection

> Logistic / cross-entropy loss is not arbitrary.

It comes from **MLE of a Bernoulli conditional model**.

Gradient:

$$
\nabla_\theta J(\theta)
=
\sum_i(p_i-y_i)x_i
$$

Gradient descent:

$$
\theta_{t+1}
=
\theta_t
-
\eta
\sum_i(p_i-y_i)x_i
$$

------------------------------------------------------------------------

## 🔴 8. Discriminative vs Generative

Logistic regression models directly:

$$
P(Y\mid X)
$$

So it is **discriminative**.

Naive Bayes models:

$$
P(X\mid Y)
$$

and:

$$
P(Y)
$$

then uses Bayes’ rule.

So it is **generative**.

------------------------------------------------------------------------

## 🔴 9. Naive Bayes

Bayes:

$$
P(C\mid x)
=
\frac{P(x\mid C)P(C)}{P(x)}
$$

For choosing a class, $P(x)$ is the same for every class:

$$
\hat C
=
\arg\max_C P(x\mid C)P(C)
$$

### Naive assumption

For features $x_1,\ldots,x_d$:

$$
P(x_1,\ldots,x_d\mid C)
=
\prod_jP(x_j\mid C)
$$

So:

$$
P(C\mid x)
\propto
P(C)\prod_jP(x_j\mid C)
$$

### Exact assumption

> Features are conditionally independent **given the class**.

Not simply “features are independent.”

------------------------------------------------------------------------

## 🔴 10. Training Naive Bayes

Class prior:

$$
\hat P(C)
=
\frac{\#\text{examples in class C}}{n}
$$

Categorical feature probabilities are estimated using
frequencies/counts.

------------------------------------------------------------------------

## 🔴 11. Smoothing

Problem:

One unseen feature may get probability 0.

Because probabilities are multiplied:

$$
0\times anything=0
$$

So one zero can destroy the whole class score.

Add-one smoothing:

$$
\hat P(x_j=v\mid C)
=
\frac{N_{jvC}+1}{N_{jC}+K}
$$

General pseudocount $\alpha$:

$$
\hat P(x_j=v\mid C)
=
\frac{N_{jvC}+\alpha}{N_{jC}+\alpha K}
$$

### Memory

> Smoothing protects the model from unseen categorical events.

------------------------------------------------------------------------

## 🔴 12. Estimator vs Estimate

**Estimator:** rule/function of random data.

**Estimate:** the number after data are observed.

### Memory

``` text
Estimator = recipe
Estimate  = result
```

This becomes important in Week 4 Bias–Variance.

------------------------------------------------------------------------

## 🧠 Logistic vs Naive Bayes

| Question        | Logistic Regression | Naive Bayes                                    |
|-----------------|---------------------|------------------------------------------------|
| Models          | $P(Y|X)$            | $P(X|Y)$, $P(Y)$                               |
| Type            | Discriminative      | Generative                                     |
| Main assumption | linear log-odds     | features conditionally independent given class |
| Training idea   | MLE optimisation    | mostly counting/frequencies                    |
| Prediction      | sigmoid probability | Bayes rule                                     |

------------------------------------------------------------------------

## 🚨 Week 1 Lecture 2 — Exam Traps

- Likelihood is a function of the **parameter after data are fixed**.
- Continuous likelihood comes from a density; do not force it into the
  discrete-probability intuition.
- $\theta^Tx$ in logistic regression is log-odds, not probability.
- Naive Bayes does **not** assume unconditional feature independence.
- For class prediction, Naive Bayes can compare unnormalised class
  scores.
- One zero probability can kill a Naive Bayes score → smoothing.

------------------------------------------------------------------------

## 🧪 Week 1 Lecture 2 — Exam Check

1.  Probability vs likelihood?
2.  Why use log-likelihood?
3.  Define MLE.
4.  What exactly does logistic regression model?
5.  What is $\theta^Tx$?
6.  Where does logistic loss come from?
7.  State the logistic gradient.
8.  What is the Naive Bayes assumption?
9.  Why can $P(x)$ be ignored for class comparison?
10. Why use smoothing?
11. Estimator vs estimate?

<details>
<summary>
✅ Answers
</summary>

1.  Probability fixes the parameter; likelihood fixes observed data and
    varies the parameter.
2.  Log preserves the maximiser and changes products into sums.
3.  $\hat\theta_{MLE}=\arg\max_\theta L(\theta|x)$.
4.  $P(Y=1|x)$ through a Bernoulli conditional model.
5.  Log-odds.
6.  It is the negative log-likelihood of the Bernoulli model.
7.  $\sum_i(p_i-y_i)x_i$.
8.  Features are conditionally independent given the class.
9.  It is the same denominator for every class.
10. To stop unseen categorical events from getting zero probability.
11. Estimator = rule; estimate = realised numerical result.

</details>

------------------------------------------------------------------------

# WEEK 2 — Information Theory

## 🧭 Big Idea

Information theory turns **uncertainty** and **surprise** into numbers.

The core chain:

``` text
One outcome → Self-information
Whole variable → Entropy
Know another variable → Conditional Entropy
Compare distributions → KL / Cross-Entropy
Shared information → Mutual Information
```

------------------------------------------------------------------------

## 🔴 1. Self-information

$$
I_X(x)
=
-\log_bP_X(x)
=
\log_b\frac1{P_X(x)}
$$

### Meaning

> How surprising is this specific outcome?

Rules:

- probability 1 → zero surprise;
- lower probability → more information;
- independent information adds.

Units:

- base 2 → bits;
- base $e$ → nats;
- base 10 → dits/bans/hartleys.

------------------------------------------------------------------------

## 🟠 2. Self-information and log-odds

For event $A$:

$$
logit(A)
=
\log\frac p{1-p}
$$

Lecture connection:

$$
logit(A)=I(\neg A)-I(A)
$$

This links Week 2 back to logistic regression.

------------------------------------------------------------------------

## 🔴 3. Entropy

$$
H(X)
=
-\sum_xP(x)\log P(x)
$$

Also:

$$
H(X)=E[I_X(X)]
$$

### Meaning

> Average uncertainty / average surprise.

### Memory

``` text
Self-information = surprise of ONE outcome
Entropy          = average surprise of the variable
```

Fair binary coin:

- most unpredictable;
- entropy = 1 bit with base 2.

Biased coin:

- more predictable;
- lower entropy.

### Exam trap

Knowing only the **most probable outcome** is usually not enough to
compare two general entropies.

Entropy depends on the **whole distribution**.

------------------------------------------------------------------------

## 🔴 4. Joint Entropy

$$
H(X,Y)
=
-\sum_x\sum_y
P(x,y)\log P(x,y)
$$

Meaning:

> uncertainty in $X$ and $Y$ together.

------------------------------------------------------------------------

## 🔴 5. Conditional Entropy

$$
H(Y\mid X)
=
-\sum_x\sum_y
P(x,y)\log P(y\mid x)
$$

Meaning:

> uncertainty still left in $Y$ after $X$ is known.

Chain rule:

$$
H(Y\mid X)=H(X,Y)-H(X)
$$

and:

$$
H(X\mid Y)=H(X,Y)-H(Y)
$$

------------------------------------------------------------------------

## 🔴 6. KL Divergence

$$
D_{KL}(P\|Q)
=
\sum_xP(x)\log\frac{P(x)}{Q(x)}
$$

### Meaning

The lecture uses it to quantify the difference/divergence between two
probability distributions.

Properties:

$$
D_{KL}(P\|Q)\ge0
$$

If $P=Q$:

$$
D_{KL}(P\|Q)=0
$$

Generally:

$$
D_{KL}(P\|Q)\neq D_{KL}(Q\|P)
$$

### Exam trap

KL is **not symmetric**.

So do not treat it like an ordinary symmetric distance.

------------------------------------------------------------------------

## 🔴 7. Cross-Entropy

$$
H(P,Q)
=
-\sum_xP(x)\log Q(x)
$$

Connection:

$$
H(P,Q)
=
H(P)+D_{KL}(P\|Q)
$$

### Huge Week 1 ↔ Week 2 connection

Logistic regression negative log-likelihood is the average cross-entropy
between Bernoulli distributions.

``` text
MLE
 ↓
Negative Log-Likelihood
 ↓
Cross-Entropy
```

------------------------------------------------------------------------

## 🔴 8. Mutual Information — MI

$$
I(X;Y)
=
\sum_x\sum_y
P(x,y)
\log
\frac{P(x,y)}
{P(x)P(y)}
$$

### Meaning

> How much does knowing one variable reduce uncertainty about the other?

Core identities:

$$
I(X;Y)=H(X)-H(X\mid Y)
$$

$$
I(X;Y)=H(Y)-H(Y\mid X)
$$

$$
I(X;Y)=H(X)+H(Y)-H(X,Y)
$$

Connection to KL:

$$
I(X;Y)
=
D_{KL}
\left(
P(X,Y)\|
P_XP_Y
\right)
$$

Properties:

$$
I(X;Y)\ge0
$$

$$
I(X;Y)=I(Y;X)
$$

$$
I(X;Y)=0
\iff
X,Y\text{ independent}
$$

$$
I(X;X)=H(X)
$$

### ML meaning

High MI between feature $X$ and target $Y$:

> $X$ is informative about $Y$.

This becomes **Information Gain** in Week 3.

------------------------------------------------------------------------

## 🧠 The Information Theory Map

``` text
H(Y)               = uncertainty before X
H(Y|X)             = uncertainty after X
H(Y) - H(Y|X)      = information gained from X
                    = I(X;Y)
                    = Information Gain
```

------------------------------------------------------------------------

## 🚨 Week 2 — Exam Traps

- Rare event → high **self-information**, not necessarily high entropy
  by itself.
- Entropy describes a **distribution**, not one event.
- Conditional entropy is uncertainty **remaining**.
- KL is not symmetric.
- MI = 0 exactly when variables are independent.
- Information Gain and MI are the same expression in the decision-tree
  setting.

------------------------------------------------------------------------

## 🧪 Week 2 — Exam Check

1.  Self-information vs entropy?
2.  Why is a rare event informative?
3.  Joint entropy vs conditional entropy?
4.  State the conditional entropy chain rule.
5.  Give three KL properties.
6.  State cross-entropy in terms of entropy and KL.
7.  Explain MI in one sentence.
8.  What is MI for independent variables?
9.  Why is MI useful for feature selection?
10. Why does $H(Y)-H(Y|X)$ represent information gained?

<details>
<summary>
✅ Answers
</summary>

1.  Self-information = surprise of one outcome; entropy = average
    surprise.
2.  Because $-\log P(x)$ grows as $P(x)$ becomes smaller.
3.  Joint entropy = uncertainty together; conditional entropy =
    uncertainty left after knowing another variable.
4.  $H(Y|X)=H(X,Y)-H(X)$.
5.  Non-negative; zero when distributions match; not symmetric.
6.  $H(P,Q)=H(P)+D_{KL}(P||Q)$.
7.  Reduction in uncertainty about one variable after knowing the other.
8.  Zero.
9.  High MI means the feature carries information about the target.
10. It subtracts uncertainty remaining after $X$ from uncertainty before
    $X$.

</details>

------------------------------------------------------------------------

# WEEK 3 — Decision Trees & Feature Selection

## 🧭 Big Idea

A decision tree repeatedly asks:

> Which feature gives the cleanest / most informative split?

------------------------------------------------------------------------

## 🔴 1. Tree anatomy

- **Root / Internal node:** feature.
- **Branch:** decision rule.
- **Leaf:** target/output.

Types:

- classification tree → categorical target;
- regression tree → continuous target.

Algorithms named:

- ID3;
- C4.5;
- CART.

------------------------------------------------------------------------

## 🔴 2. Building the tree

Basic loop:

``` text
1. Measure candidate splits.
2. Choose the best split.
3. Split the data.
4. Repeat inside each branch.
5. Stop before useless complexity.
```

For real-valued features, thresholds may be used.

------------------------------------------------------------------------

## 🔴 3. Gini Impurity

$$
Gini(p)=1-\sum_i p_i^2
$$

- low Gini → cleaner node;
- high Gini → more mixed node.

Used by CART.

------------------------------------------------------------------------

## 🔴 4. Information Gain

$$
IG(Y,X)=H(Y)-H(Y\mid X)
$$

### Meaning

> How much uncertainty about the label disappears after splitting on
> feature $X$?

### Decision rule

Choose the feature with **largest IG**.

### Calculation pattern

``` text
Entropy before split
        -
Weighted entropy after split
        =
Information Gain
```

Conditional entropy after a split:

$$
H(Y\mid X)
=
\sum_xP(X=x)H(Y\mid X=x)
$$

------------------------------------------------------------------------

## 🔥 5. Information Gain = Mutual Information

$$
IG(Y,X)
=
H(Y)-H(Y\mid X)
$$

But:

$$
I(X;Y)
=
H(Y)-H(Y\mid X)
$$

Therefore:

$$
IG(Y,X)=I(X;Y)
$$

This is one of the strongest Week 2 → Week 3 connections.

------------------------------------------------------------------------

## 🔴 6. Recursive splitting

One split is often not enough.

After choosing the best root:

> repeat the same process inside each branch.

------------------------------------------------------------------------

## 🔴 7. Overfitting

A tree can become too deep and fit noise / accidental patterns.

Two lecture methods:

### Early stopping

Stop growth before the tree becomes too complex.

### Post-pruning

Grow the tree, then remove unnecessary branches.

### Memory

> Perfect training fit does not automatically mean good generalisation.

------------------------------------------------------------------------

## 🟠 8. Limitations

### Unstable

Small data changes can produce a different tree.

### Greedy

The algorithm chooses a locally good split and does not backtrack
through all possible trees.

### May be less accurate

Other methods can outperform a single tree.

Ensembles named in the lecture:

- Random Forest;
- Gradient Boosting / XGBoost.

------------------------------------------------------------------------

## 🔴 9. MI Feature Selection

Goal:

$$
\arg\max_{S\subseteq F}I(Y;S)
$$

But searching every subset is too expensive.

Greedy start:

$$
S=\emptyset
$$

First feature:

$$
f_{max}
=
\arg\max_{X_i\in F}I(Y;X_i)
$$

Later features use:

$$
I(Y;X_i)
-
\beta
\sum_{X_s\in S}
I(X_s;X_i)
$$

### Meaning

A good feature should be:

1.  informative about $Y$;
2.  not too redundant with already-selected features.

### Memory

``` text
Useful for target
      -
Repeated information
```

------------------------------------------------------------------------

## 🚨 Week 3 Decision Tree — Exam Traps

- Do not choose the feature with the lowest IG. **Largest IG wins.**
- Conditional entropy after split must be **weighted** by branch
  probabilities.
- A pure node has entropy 0.
- Greedy does not mean random; it means local best choice without global
  backtracking.
- Deep tree + perfect training fit can still overfit.

------------------------------------------------------------------------

## 🧪 Week 3 Decision Tree — Exam Check

Suppose 10 examples contain 5 positive and 5 negative labels.

A feature $X$ creates:

- $X=0$: 4 examples → 3 positive, 1 negative.
- $X=1$: 6 examples → 2 positive, 4 negative.

1.  What is $H(Y)$?
2.  Write $H(Y|X)$ as a weighted expression.
3.  Write the IG expression.
4.  Should a larger or smaller IG be preferred?
5.  Explain why IG is MI.
6.  Give two methods to control tree overfitting.
7.  Explain the redundancy penalty in greedy MI feature selection.

<details>
<summary>
✅ Answers
</summary>

1.  With a 50/50 binary label, $H(Y)=1$ bit if base 2 is used.
2.  $\frac4{10}H(3/4,1/4)+\frac6{10}H(2/6,4/6)$.
3.  $IG(Y,X)=H(Y)-H(Y|X)$.
4.  Larger.
5.  Both equal $H(Y)-H(Y|X)$.
6.  Early stopping and post-pruning.
7.  It discourages selecting a new feature that repeats information
    already present in selected features.

</details>

------------------------------------------------------------------------

# WEEK 3 — Confidence Certificates for Classification

## 🧭 Big Idea

Observed test error is not the true population error.

We want a statement like:

> “With confidence $1-\delta$, the true error is no larger than this
> bound.”

------------------------------------------------------------------------

## 🔴 1. True error vs Observed error

Classifier:

$$
c:X\rightarrow Y
$$

True error:

$$
c_D
=
P_{(X,Y)\sim D}(c(X)\neq Y)
$$

Observed error on sample $S$:

$$
\hat c_S
=
\frac1n
\sum_{i=1}^n
I[c(x_i)\neq y_i]
$$

### Meaning

``` text
c_D       = unknown real/population error
ĉ_S       = error we observed on a finite sample
```

If $c$ is fixed, $c_D$ is a number.

If $c$ is learned from random sample $S$, the resulting classifier and
its true error depend on $S$.

------------------------------------------------------------------------

## 🔴 2. Test Set Bound setup

For the Test Set Bound:

- $c$ is already trained/fixed;
- $S$ is an **independent test set**;
- examples are i.i.d.

Each test point is like a Bernoulli trial:

``` text
1 = classifier makes an error
0 = classifier is correct
```

Number of errors:

$$
n\hat c_S
$$

is Binomial with mean:

$$
nc_D
$$

------------------------------------------------------------------------

## 🔴 3. Exact Binomial idea

If $k$ errors are observed in $n$ test points, the Binomial CDF is:

$$
Bin(n,k,p)
=
\sum_{i=0}^{k}
\binom ni
p^i(1-p)^{n-i}
$$

Meaning:

> If the true error were $p$, what is the probability of seeing at most
> $k$ errors?

The slides then define the **pivot**:

$$
\overline{Bin}(n,k,\delta)
=
\max\{p:Bin(n,k,p)\ge\delta\}
$$

Conceptually:

> Find the largest true error rate still compatible with seeing only $k$
> errors at tail level $\delta$.

### Exact Test Set Bound

With probability at least $1-\delta$:

$$
c_D
\le
\overline{Bin}
\left(
n,n\hat c_S,\delta
\right)
$$

### What matters most

You usually do **not** calculate this exact pivot by hand.

The lecture says numerical methods can compute the tight version.

------------------------------------------------------------------------

## 🔴 4. Simplified Test Set Bound

The exam-friendly corollary:

$$
c_D
\le
\hat c_S
+
\sqrt{
\frac{\ln(1/\delta)}
{2n}
}
$$

with probability at least:

$$
1-\delta
$$

### Read it in English

``` text
True Error
≤
Observed Test Error
+
Uncertainty Margin
```

### Formula symbols

| Symbol     | Meaning                     |
|------------|-----------------------------|
| $c_D$      | true error                  |
| $\hat c_S$ | observed test error         |
| $n$        | independent test-set size   |
| $\delta$   | allowed failure probability |
| $1-\delta$ | confidence                  |

### Effects

Larger $n$:

$$
\text{smaller margin}
$$

Smaller $\delta$ / higher confidence:

$$
\text{larger margin}
$$

------------------------------------------------------------------------

## 🔴 5. Reverse the bound to find test size

If you want:

$$
c_D\le \hat c_S+\epsilon
$$

then require:

$$
\epsilon
\ge
\sqrt{\frac{\ln(1/\delta)}{2n}}
$$

Square:

$$
\epsilon^2
\ge
\frac{\ln(1/\delta)}{2n}
$$

Rearrange:

$$
n
\ge
\frac{\ln(1/\delta)}
{2\epsilon^2}
$$

### Memory

> “minimum test size” → final answer should look like $n\ge...$

------------------------------------------------------------------------

## 🚨 6. Why independent test data matters

The test-set derivation needs i.i.d. error indicators.

If the same sample trained the classifier:

- $c$ depends on that sample;
- the errors depend on the same learned $c$;
- the simple test-set argument is no longer valid.

### Memory

``` text
Train on S?
→ Test Set Bound cannot be copied blindly.

Independent test S?
→ Test Set Bound setup is valid.
```

------------------------------------------------------------------------

## 🔴 7. Occam’s Razor Bound

Goal:

> Can we get a confidence guarantee when $S$ is the **training set**?

Before seeing $S$, define a prior/bet:

$$
P(c)
$$

over a **countable** set of classifiers.

The exact theorem uses:

$$
\delta P(c)
$$

instead of simply $\delta$.

### Exact idea

With probability at least $1-\delta$, the guarantee holds
**simultaneously for all candidate classifiers**:

$$
c_D
\le
\overline{Bin}
\left(
n,n\hat c_S,\delta P(c)
\right)
$$

### Simplified Occam corollary

$$
c_D
\le
\hat c_S
+
\sqrt{
\frac{
\log(1/P(c))
+
\log(1/\delta)
}
{2n}
}
$$

with probability at least $1-\delta$.

------------------------------------------------------------------------

## 🔥 8. Why “Occam”?

The complexity term is:

$$
\log\frac1{P(c)}
$$

This is the **self-information** of classifier $c$ under the prior bet.

Higher prior probability:

$$
P(c)\uparrow
$$

means:

$$
\log(1/P(c))\downarrow
$$

so the bound is tighter.

### Week 2 ↔ Week 3 connection

``` text
Self-information
      ↓
log(1 / P(c))
      ↓
Classifier complexity in Occam bound
```

------------------------------------------------------------------------

## 🔴 9. Union Bound

$$
P(A\cup B)
\le
P(A)+P(B)
$$

Repeatedly:

> probability that **any** bad event happens ≤ sum of individual
> bad-event probabilities.

In the Occam proof, each classifier receives failure budget:

$$
\delta P(c)
$$

and:

$$
\sum_c\delta P(c)=\delta
$$

This allows one high-confidence statement to hold across all candidates.

------------------------------------------------------------------------

## 🧠 Test Set vs Occam

|                 | Test Set Bound           | Occam Bound                                      |
|-----------------|--------------------------|--------------------------------------------------|
| Data            | independent test set     | training sample                                  |
| Classifier      | fixed before test sample | chosen from candidates using training sample     |
| Complexity term | no $P(c)$                | includes $\log(1/P(c))$                          |
| Main assumption | i.i.d. test sample       | i.i.d. sample + countable candidates             |
| Core proof idea | Binomial error count     | Test bound + prior failure budgets + union bound |

------------------------------------------------------------------------

## 🚨 Week 3 Bounds — Exam Traps

- 99% confidence means:

$$
\delta=0.01
$$

not $0.99$.

- The training-set size is irrelevant to the simple Test Set Bound if
  the question gives a separate independent test set.
- More confidence makes the margin **larger**, not smaller.
- More test data makes the margin smaller.
- Do not apply the test-set formula blindly to training error.
- Occam’s $P(c)$ is a prior/bet over candidate classifiers defined
  before seeing the training set.

------------------------------------------------------------------------

## 🧪 Week 3 Bounds — Exam Check

1.  True error vs observed error?
2.  Why is $n\hat c_S$ Binomial for a fixed classifier and independent
    test set?
3.  State the simplified Test Set Bound.
4.  At 99% confidence, what is $\delta$?
5.  What happens to the margin when $n$ grows?
6.  Why is the training set different?
7.  State the Occam complexity term.
8.  What does the union bound do?
9.  If the allowed gap is $\epsilon$, write the minimum-$n$ formula for
    one fixed classifier.

<details>
<summary>
✅ Answers
</summary>

1.  True error is population error; observed error is the finite-sample
    fraction of mistakes.
2.  Each independent test example gives an error/correct Bernoulli trial
    with error probability $c_D$.
3.  $c_D\le\hat c_S+\sqrt{\ln(1/\delta)/(2n)}$.
4.  $0.01$.
5.  It shrinks.
6.  The classifier depends on the training data, so the simple i.i.d.
    error argument used for the fixed classifier is lost.
7.  $\log(1/P(c))$.
8.  It controls the probability that any one of many bad events occurs
    by summing failure probabilities.
9.  $n\ge\ln(1/\delta)/(2\epsilon^2)$.

</details>

------------------------------------------------------------------------

# WEEK 4 — Bayesian Inference & MAP

## 🧭 Big Idea

MLE gives one best-fitting parameter.

Bayesian inference asks:

> What did I believe before data, and how should the data update that
> belief?

``` text
Prior × Likelihood
        ↓
     Posterior
```

------------------------------------------------------------------------

## 🔴 1. Frequentist vs Bayesian view

### Frequentist

- $\theta$ is unknown but fixed.
- Data vary across repeated samples.
- MLE is a frequentist estimator.

### Bayesian

- uncertainty about $\theta$ is represented by a probability
  distribution;
- start with prior;
- update using data;
- obtain posterior.

------------------------------------------------------------------------

## 🔴 2. Bayes’ rule for a parameter

$$
p(\theta\mid D)
=
\frac{
p(D\mid\theta)p(\theta)
}{
p(D)
}
$$

| Term          | Meaning    |
|---------------|------------|
| $p(\theta)$   | prior      |
| $p(D|\theta)$ | likelihood |
| $p(\theta|D)$ | posterior  |
| $p(D)$        | evidence   |

Evidence:

$$
p(D)
=
\int
p(D\mid\theta)p(\theta)d\theta
$$

It normalises the posterior.

For finding the posterior maximiser:

$$
p(\theta\mid D)
\propto
p(D\mid\theta)p(\theta)
$$

because $p(D)$ does not depend on $\theta$.

------------------------------------------------------------------------

## 🔴 3. Beta prior

For probability parameter:

$$
0\le\theta\le1
$$

use:

$$
\theta\sim Beta(\alpha,\beta)
$$

Important shapes:

- $Beta(1,1)$: uniform.
- $Beta(2,2)$: symmetric and downweights extremes.
- $Beta(8,2)$: favours larger $\theta$.

### Conjugacy

Beta prior + Bernoulli data → Beta posterior.

That is a **conjugate** prior-likelihood pair.

------------------------------------------------------------------------

## 🔴 4. Beta–Bernoulli update

Prior:

$$
Beta(\alpha,\beta)
$$

Data:

- $S$ successes;
- $n-S$ failures.

Posterior:

$$
\theta\mid D
\sim
Beta(
\alpha+S,
\beta+n-S
)
$$

### Memory

``` text
α gets successes
β gets failures
```

------------------------------------------------------------------------

## 🔴 5. MLE vs MAP vs Posterior Mean

### MLE

$$
\hat\theta_{MLE}
=
\frac Sn
$$

Data only.

### MAP

$$
\hat\theta_{MAP}
=
\arg\max_\theta p(\theta\mid D)
$$

For the interior Beta posterior mode:

$$
\hat\theta_{MAP}
=
\frac{
S+\alpha-1
}{
n+\alpha+\beta-2
}
$$

### Posterior Mean

$$
E[\theta\mid D]
=
\frac{
S+\alpha
}{
n+\alpha+\beta
}
$$

### One-line comparison

``` text
MLE            = likelihood peak
MAP            = posterior peak
Posterior mean = posterior average
```

### 🔥 Exam trap

MAP and posterior mean are **not the same**.

MAP uses:

$$
\alpha-1,\beta-1
$$

Posterior mean uses:

$$
\alpha,\beta
$$

------------------------------------------------------------------------

## 🟠 6. MAP boundary condition

The interior MAP formula should not be used blindly.

It describes the interior mode when the posterior Beta parameters both
exceed 1.

Otherwise, a mode may be at a boundary.

This is a technical point, but it is explicitly taught.

------------------------------------------------------------------------

## 🔴 7. Prior strength

A more concentrated prior has stronger influence.

With a fixed prior and more data:

> the data become more dominant.

------------------------------------------------------------------------

## 🔥 8. MAP = Regularisation

General MAP:

$$
\hat w_{MAP}
=
\arg\max_w
p(D\mid w)p(w)
$$

Take negative logs:

$$
\hat w_{MAP}
=
\arg\min_w
\left[
-\log p(D\mid w)
-
\log p(w)
\right]
$$

Interpretation:

``` text
MAP objective
=
data-fit term
+
prior penalty
```

------------------------------------------------------------------------

## 🔴 9. Gaussian → L2

If:

$$
w\sim N(0,\tau^2I)
$$

then:

$$
-\log p(w)
=
\frac1{2\tau^2}
\|w\|_2^2
+C
$$

So MAP adds:

$$
L2
$$

penalty.

Smaller $\tau^2$:

- prior more concentrated near zero;
- stronger penalty.

### Memory

> Gaussian → squares → L2.

------------------------------------------------------------------------

## 🔴 10. Laplace → L1

Independent zero-centred Laplace prior:

$$
-\log p(w)
=
\frac1b\|w\|_1+C
$$

So MAP adds:

$$
L1
$$

penalty.

### Memory

> Laplace → absolute values → L1.

------------------------------------------------------------------------

## 🔴 11. Full Bayesian Inference

MAP keeps only one number:

> posterior mode.

Full Bayes keeps:

$$
p(\theta\mid D)
$$

the **whole posterior**.

It can answer:

- mode;
- mean;
- probability of intervals;
- predictive probability.

------------------------------------------------------------------------

## 🔴 12. Bayesian Prediction

For a future Bernoulli observation:

$$
P(X_{new}=1\mid D)
=
\int_0^1
\theta p(\theta\mid D)d\theta
$$

For Beta–Bernoulli:

$$
P(X_{new}=1\mid D)
=
E[\theta\mid D]
$$

### Meaning

> Do not pretend one parameter value is certainly correct. Average over
> parameter uncertainty.

------------------------------------------------------------------------

## 🟠 13. Aleatoric vs Epistemic

### Aleatoric

Randomness in the outcome itself.

Even if $\theta$ is known, the next coin toss is random.

### Epistemic

Uncertainty about the unknown parameter/model because knowledge/data are
limited.

The posterior represents this parameter uncertainty.

The lecture treats this as useful intuition, not a deep topic.

------------------------------------------------------------------------

## 🧠 The Coin Master Template

Given:

$$
n,\quad S,\quad Beta(\alpha,\beta)
$$

do this:

``` text
1. Posterior
   Beta(α + S, β + n - S)

2. MLE
   S / n

3. MAP
   (S + α - 1) / (n + α + β - 2)

4. Posterior Mean
   (S + α) / (n + α + β)

5. Next-success Bayesian prediction
   same as posterior mean
```

------------------------------------------------------------------------

## 🚨 Week 4 Lecture 1 — Exam Traps

- Evidence $p(D)$ is ignored only when finding the MAP maximiser because
  it is constant in $\theta$.
- MAP is Bayesian but still a **point estimate**.
- Full Bayes keeps the whole posterior.
- Stronger prior → stronger effect, especially with limited data.
- Gaussian prior → L2; Laplace prior → L1.
- Posterior mean formula is different from MAP.

------------------------------------------------------------------------

## 🧪 Week 4 Lecture 1 — Exam Check

A coin is tossed $n=20$ times with $S=14$ heads.

Prior:

$$
Beta(3,2)
$$

Find:

1.  posterior distribution;
2.  MLE;
3.  MAP;
4.  posterior mean;
5.  Bayesian probability that the next toss is heads;
6.  explain why MAP and posterior mean differ.

<details>
<summary>
✅ Answers
</summary>

1.  $Beta(17,8)$.
2.  $14/20=0.7$.
3.  $(14+3-1)/(20+3+2-2)=16/23$.
4.  $(14+3)/(20+3+2)=17/25$.
5.  $17/25$.
6.  MAP is the posterior mode; posterior mean is the average of the
    posterior distribution.

</details>

------------------------------------------------------------------------

# WEEK 4 — Bias–Variance Analysis

## 🧭 Big Idea

One dataset gives one estimate.

But what if we repeated data collection many times?

Would the estimator:

- land around the correct place?
- jump around a lot?

These are **bias** and **variance**.

------------------------------------------------------------------------

## 🔴 1. Estimator is random

An estimator:

$$
\hat\theta_n
$$

depends on a finite random dataset.

Different datasets → different estimates.

So before seeing data, the estimator is a random variable.

------------------------------------------------------------------------

## 🔴 2. Bias

True parameter:

$$
\theta^*
$$

Bias:

$$
Bias(\hat\theta)
=
E[\hat\theta]-\theta^*
$$

Unbiased:

$$
E[\hat\theta]=\theta^*
$$

### Memory

> Bias = Is the **average** estimate shifted away from truth?

------------------------------------------------------------------------

## 🔴 3. Variance of an estimator

$$
Var(\hat\theta)
=
E
\left[
(\hat\theta-E[\hat\theta])^2
\right]
$$

### Memory

> Variance = How much do estimates move around across datasets?

------------------------------------------------------------------------

## 🔴 4. MSE decomposition

$$
MSE
=
E[(\hat\theta-\theta^*)^2]
$$

and:

$$
MSE
=
Bias(\hat\theta)^2
+
Var(\hat\theta)
$$

### Memory

``` text
Total squared estimation error
=
systematic shift²
+
instability
```

------------------------------------------------------------------------

## 🔴 5. Bernoulli MLE

$$
\hat\theta_{MLE}
=
\frac1n\sum_iX_i
$$

Bias:

$$
Bias(\hat\theta_{MLE})=0
$$

Variance:

$$
Var(\hat\theta_{MLE})
=
\frac{\theta(1-\theta)}n
$$

### Meaning

More data:

$$
n\uparrow
\Rightarrow
Variance\downarrow
$$

------------------------------------------------------------------------

## 🔴 6. Bernoulli MAP

$$
\hat\theta_{MAP}
=
\frac{
\sum_iX_i+\alpha-1
}{
n+\alpha+\beta-2
}
$$

Expectation:

$$
E[\hat\theta_{MAP}]
=
\frac{
n\theta+\alpha-1
}{
n+\alpha+\beta-2
}
$$

Bias:

$$
Bias(\hat\theta_{MAP})
=
\frac{
n\theta+\alpha-1
}{
n+\alpha+\beta-2
}
-\theta
$$

Variance:

$$
Var(\hat\theta_{MAP})
=
\frac{
n\theta(1-\theta)
}{
(n+\alpha+\beta-2)^2
}
$$

### Core idea

The prior can:

- introduce bias;
- reduce variance.

That is a **bias–variance trade-off**.

------------------------------------------------------------------------

## 🔴 7. What does $E[\hat\theta]$ mean?

Imagine:

``` text
Dataset 1 → estimate
Dataset 2 → estimate
Dataset 3 → estimate
...
```

Then:

$$
E[\hat\theta]
$$

is the average estimate over repeated datasets generated in the same
way.

It is **not** “the true parameter.”

------------------------------------------------------------------------

## 🟠 8. General regression intuition

High variance:

- learned model changes a lot between datasets;
- often linked to overfitting.

High bias:

- learned model is systematically too simple/wrong;
- often linked to underfitting.

The lecture only gives this as brief intuition.

------------------------------------------------------------------------

## 🧠 MLE vs MAP through Bias–Variance

|                | MLE                        | MAP                     |
|----------------|----------------------------|-------------------------|
| Prior used?    | No                         | Yes                     |
| Bernoulli bias | 0                          | can be non-zero         |
| Variance       | $\theta(1-\theta)/n$       | can be reduced by prior |
| Main trade-off | unbiased but may vary more | bias may buy stability  |

------------------------------------------------------------------------

## 🚨 Week 4 Lecture 2 — Exam Traps

- Bias is **not** the error of one estimate.
- Variance is **not** distance from truth.
- MSE uses **Bias squared**.
- $E[\hat\theta]$ means average over repeated datasets.
- A biased estimator can still have lower MSE.

------------------------------------------------------------------------

## 🧪 Week 4 Lecture 2 — Exam Check

Estimator A:

$$
Bias=0,\qquad Variance=0.09
$$

Estimator B:

$$
Bias=0.2,\qquad Variance=0.01
$$

1.  Compute both MSEs.
2.  Which has greater bias?
3.  Which has greater variance?
4.  Which has smaller MSE?
5.  Why can a biased estimator still be useful?

<details>
<summary>
✅ Answers
</summary>

A:

$$
MSE_A=0^2+0.09=0.09
$$

B:

$$
MSE_B=0.2^2+0.01=0.05
$$

B has greater bias.

A has greater variance.

B has smaller MSE.

A biased estimator can be useful if the reduction in variance is large
enough to reduce total MSE.

</details>

------------------------------------------------------------------------

# WEEK 5 — Bayesian Networks: Representation

## 🧭 Big Idea

A full joint probability table becomes huge.

Bayesian Networks use **conditional independence** to represent the
joint distribution more compactly.

------------------------------------------------------------------------

## 🔴 1. Curse of Dimensionality

For $d$ binary variables, a full joint distribution needs:

$$
2^d-1
$$

free probability values.

Why $-1$?

Because all joint probabilities must sum to 1.

------------------------------------------------------------------------

## 🔴 2. Bayesian Network = DAG

A Bayesian Network is a:

**Directed Acyclic Graph (DAG)**.

- node → random variable;
- directed edge → direct probabilistic influence/dependence;
- acyclic → no directed cycle.

------------------------------------------------------------------------

## 🔥 3. The most important Week 5 formula

$$
P(X_1,\ldots,X_n)
=
\prod_{i=1}^n
P(X_i\mid Parents(X_i))
$$

### Exam method

For every node ask:

> Who are its parents?

Then write one factor.

Example:

``` text
A → B
A → C
B → D
C → D
D → E
```

Joint:

$$
P(A,B,C,D,E)
=
P(A)
P(B\mid A)
P(C\mid A)
P(D\mid B,C)
P(E\mid D)
$$

------------------------------------------------------------------------

## 🔴 4. CPT — Conditional Probability Table

For a discrete node, a CPT gives its distribution for every combination
of parent values.

### Binary parameter shortcut

For a binary child with $k$ binary parents:

$$
2^k
$$

parent configurations exist.

Each row needs one free Bernoulli probability.

So:

$$
\boxed{\text{free parameters}=2^k}
$$

For a binary root:

$$
1
$$

free parameter.

### Example

If binary $D$ has 2 binary parents:

$$
2^2=4
$$

free parameters.

### Why this matters

Bayesian Networks save parameters by removing unnecessary dependencies.

------------------------------------------------------------------------

## 🔴 5. Naive Bayes is a Bayesian Network

``` text
      Y
   /  |  \
 X1  X2  X3
```

The graph says:

$$
X_i
$$

are conditionally independent given $Y$.

So Naive Bayes from Week 1 is a special Bayesian Network.

------------------------------------------------------------------------

# 🔴 6. Standard structures

## Chain

``` text
A → B → C
```

Condition on $B$:

$$
A\perp C\mid B
$$

------------------------------------------------------------------------

## Fork / Common Cause

``` text
A ← B → C
```

Condition on $B$:

$$
A\perp C\mid B
$$

------------------------------------------------------------------------

## Collider / Common Effect

``` text
A → B ← C
```

Without observing $B$ or its descendants:

$$
A\perp C
$$

Conditioning on the collider can open the path:

$$
A\not\perp C\mid B
$$

### Memory

``` text
Chain/Fork:
observing middle → BLOCKS

Collider:
middle unobserved → BLOCKED
observing collider/descendant → can OPEN
```

------------------------------------------------------------------------

## 🔴 7. Local Markov Property

Each node is conditionally independent of its non-descendants given its
parents.

Memory:

> “I know my parents → I can ignore my non-descendants.”

------------------------------------------------------------------------

## 🔴 8. Markov Blanket

Markov blanket of $X$:

1.  parents of $X$;
2.  children of $X$;
3.  co-parents of $X$’s children.

Then:

$$
X
\perp
\text{other nodes}
\mid
MB(X)
$$

### Memory

> Parents + Children + Children’s other parents.

------------------------------------------------------------------------

## 🔥 9. D-Separation

Two nodes are d-separated by observed set $Z$ when:

> **all paths** between them are blocked.

Then:

$$
A\perp C\mid Z
$$

### Golden rule

> To claim independence, **every path must be blocked**.

One blocked path is not enough.

------------------------------------------------------------------------

## 🔴 10. Blocking rules

### Chain

``` text
A → B → C
```

If $B$ is observed:

> blocked.

### Fork

``` text
A ← B → C
```

If $B$ is observed:

> blocked.

### Collider

``` text
A → B ← C
```

Blocked when:

- $B$ is not observed;
- no descendant of $B$ is observed.

Conditioning on the collider or a descendant can open the path.

------------------------------------------------------------------------

## 🟠 11. Explaining Away

``` text
Sprinkler → WetGrass ← Rain
```

If WetGrass is observed:

- Sprinkler and Rain can become dependent.

If Rain is then confirmed:

- less need to explain WetGrass using Sprinkler.

This is **explaining away**.

------------------------------------------------------------------------

## 🟠 12. Pros and Cons

Advantages:

- interpretable graph;
- represents complex probabilistic relationships;
- combines prior knowledge and data;
- generative approach.

Disadvantages:

- may require many probabilities;
- inference can be computationally difficult.

------------------------------------------------------------------------

## 🚨 Week 5 Lecture 1 — Exam Traps

- An arrow is not permission to ignore all other paths.
- Conditional independence requires checking **all paths**.
- Chain/fork and collider behave oppositely when conditioning on the
  middle node.
- In parameter counting, count **free probabilities**, not both $P(X=0)$
  and $P(X=1)$ for the same binary row.
- The joint factorisation comes from **parents**, not from simply
  following one path.

------------------------------------------------------------------------

## 🧪 Week 5 Lecture 1 — Exam Check

Use:

``` text
A → B
A → C
B → D
C → D
D → E
```

1.  Write the full joint factorisation.
2.  If all variables are binary, count free CPT parameters.
3.  Is $B\perp C\mid A$?
4.  Is $A\perp D\mid B$?
5.  Is $A\perp E\mid D$?
6.  Is $B\perp E\mid D$?
7.  Find the Markov blanket of $D$.

<details>
<summary>
✅ Answers
</summary>

1.  

$$
P(A)P(B|A)P(C|A)P(D|B,C)P(E|D)
$$

2.  

- $A$: $1$
- $B|A$: $2$
- $C|A$: $2$
- $D|B,C$: $4$
- $E|D$: $2$

Total:

$$
11
$$

3.  Yes.
4.  No. $A\to C\to D$ remains open.
5.  Yes. All paths to $E$ pass through observed $D$.
6.  Yes. The direct chain $B\to D\to E$ is blocked by observed $D$, and
    the remaining routes are also blocked.
7.  Parents $B,C$, child $E$, and no extra co-parent of $E$:
    $\{B,C,E\}$.

</details>

------------------------------------------------------------------------

# WEEK 5 — Bayesian Networks: Learning & Exact Inference

## 🧭 Big Idea

Week 5 Lecture 1:

> How do we **represent** the probability model?

Week 5 Lecture 2:

> How do we **learn CPT values** and **answer probability questions**
> using it?

------------------------------------------------------------------------

## 🔴 1. Learning CPT parameters

The lecture assumes the graph structure is known.

Then learn conditional probabilities.

Most common method:

> MLE by counting.

MAP can also be used.

### Mental model

For each parent configuration:

> count how often each child value occurs.

------------------------------------------------------------------------

## 🔴 2. Diagnosis vs Prediction

### Diagnosis

Cause from effect:

$$
P(Cause\mid Effect)
$$

Example:

$$
P(Rain\mid WetGrass)
$$

### Prediction

Effect from cause:

$$
P(Effect\mid Cause)
$$

Example:

$$
P(WetGrass\mid Rain)
$$

------------------------------------------------------------------------

## 🟠 3. Other inference applications named

Classification:

$$
\max_{class}P(class\mid data)
$$

Decision making uses probability-weighted utility:

$$
\sum_i
P(Effect_i\mid Cause)
\times
Utility(Effect_i\mid Cause)
$$

Know the idea; the lecture does not develop a full decision-theory unit
here.

------------------------------------------------------------------------

## 🔴 4. Three variable sets

### Evidence $E$

Known / observed.

### Query $X$

What we want.

### Hidden / non-evidence $Y$

Not observed and not directly wanted.

But hidden variables must still be handled.

------------------------------------------------------------------------

## 🔴 5. Exact inference

$$
P(X\mid E)
=
\frac{P(X,E)}{P(E)}
$$

Write:

$$
P(X\mid E)
=
\alpha P(X,E)
$$

where:

$$
\alpha=\frac1{P(E)}
$$

If hidden variables $Y$ exist:

$$
P(X\mid E)
=
\alpha
\sum_Y
P(X,E,Y)
$$

### Core word

$$
\sum_Y
$$

is **marginalisation**.

------------------------------------------------------------------------

## 🔥 6. Enumeration method

Do this every time:

``` text
1. Fix evidence values.
2. Fix the query value you are calculating.
3. Identify hidden variables.
4. List every possible hidden assignment.
5. Write the BN joint factorisation.
6. Calculate each complete-assignment term.
7. Add the terms.
8. Normalise if the query is conditional.
```

### Memory

> Fixed variables stay fixed. Hidden variables visit every possible
> value.

------------------------------------------------------------------------

## 🔴 7. Wet Grass factorisation

For:

``` text
       Cloudy
       /    \
      ↓      ↓
Sprinkler   Rain
      \      /
       ↓    ↓
       WetGrass
```

$$
P(C,S,R,W)
=
P(C)
P(S\mid C)
P(R\mid C)
P(W\mid S,R)
$$

Suppose we want:

$$
P(W=1,C=1)
$$

and $S,R$ are hidden.

Then:

$$
P(W=1,C=1)
=
\sum_S\sum_R
P(W=1,S,R,C=1)
$$

For binary $S,R$:

``` text
S=0,R=0
S=0,R=1
S=1,R=0
S=1,R=1
```

Four terms.

------------------------------------------------------------------------

## 🔴 8. Conditional inference

$$
P(W=1\mid C=1)
=
\frac{
P(W=1,C=1)
}{
P(C=1)
}
$$

Using the BN factorisation:

$$
P(W=1,C=1)
=
\sum_S\sum_R
P(C=1)
P(S\mid C=1)
P(R\mid C=1)
P(W=1\mid S,R)
$$

The common $P(C=1)$ can cancel with the denominator in this example.

------------------------------------------------------------------------

## 🔴 9. MAP inference in a Bayesian Network

Given evidence $E=e$, choose the most likely assignment to query
variables:

$$
MAP(X\mid E=e)
=
\arg\max_x
P(X=x\mid E=e)
$$

### Do not confuse two uses of MAP

``` text
Week 4:
MAP parameter estimation
→ most probable parameter value

Week 5:
MAP inference
→ most probable query assignment given evidence
```

Same posterior-maximisation idea, different object being maximised.

------------------------------------------------------------------------

## 🟠 10. Computational Complexity

Enumeration can become expensive because hidden assignments grow
exponentially.

The lecture gives complexity of the enumeration form as:

$$
O(nm^n)
$$

where:

- $n$ = number of non-evidence variables;
- $m$ = number of values each can take.

Advanced exact methods are named but **not covered**:

- Variable Elimination;
- Clustering;
- Sum-Product / Belief Propagation.

### 80/20 decision

Know their names only as “methods beyond enumeration.”

Do not spend core revision time deriving them.

------------------------------------------------------------------------

## 🚨 Week 5 Lecture 2 — Exam Traps

- Hidden variable does not mean “ignore it.” It means **sum it out**.
- If one binary hidden variable is free → usually two assignments.
- If two binary hidden variables are free → usually four assignments.
- Do not sum over a variable already fixed by evidence/query.
- Factorise each complete assignment using **parents**.
- Conditional probability may require normalisation.
- MAP inference and MAP parameter estimation are related but not
  identical tasks.

------------------------------------------------------------------------

## 🧪 Week 5 Lecture 2 — Exam Check

Use:

``` text
A → B → C
```

All variables are binary.

1.  Write the joint distribution.
2.  To find $P(A=1,C=1)$, which variable is hidden?
3.  Write the marginalisation sum.
4.  Why are both values of $B$ included?
5.  Explain evidence/query/hidden variables.
6.  State the general exact-inference formula.
7.  What is MAP inference?
8.  Why does enumeration become expensive?

<details>
<summary>
✅ Answers
</summary>

1.  

$$
P(A,B,C)=P(A)P(B|A)P(C|B)
$$

2.  $B$.

3.  

$$
P(A=1,C=1)
=
P(A=1,B=0,C=1)
+
P(A=1,B=1,C=1)
$$

4.  Because $B$ is not observed or fixed by the query; either state can
    contribute.
5.  Evidence = known, query = wanted, hidden = neither known nor wanted
    but must be marginalised.
6.  $P(X|E)=\alpha\sum_YP(X,E,Y)$.
7.  Choose the query assignment with largest posterior probability given
    evidence.
8.  The number of hidden assignments grows exponentially.

</details>

------------------------------------------------------------------------

# 🧠 THE 20% THAT CONNECTS 80% OF THE MODULE

If you remember only one map, remember this:

``` text
WEEK 1
Probability
   ↓
Conditional Probability
   ↓
Bayes Rule
   ↓
Likelihood
   ↓
MLE
   ├── Logistic Regression
   └── Naive Bayes

WEEK 2
Probability
   ↓
Self-information
   ↓
Entropy
   ↓
Conditional Entropy
   ↓
Mutual Information

WEEK 3
Mutual Information
   ↓
Information Gain
   ↓
Decision Trees / Feature Selection

Independent test errors
   ↓
Binomial
   ↓
Test Set Bound

Many candidate classifiers
   ↓
Prior failure budgets
   ↓
Union Bound
   ↓
Occam Bound

WEEK 4
Likelihood × Prior
   ↓
Posterior
   ├── MAP → Regularisation
   │          Gaussian → L2
   │          Laplace  → L1
   │
   └── Full Bayes
       ├── Posterior Mean
       └── Bayesian Prediction

Repeated datasets
   ↓
Estimator distribution
   ↓
Bias + Variance
   ↓
MSE

WEEK 5
Joint Probability
   ↓
Conditional Independence
   ↓
Bayesian Network
   ↓
Factorisation + CPT
   ↓
D-Separation
   ↓
Inference
   ↓
Marginalisation
```

------------------------------------------------------------------------

# 🧭 Formula Trigger Map

| If the question says…                               | Think…                          |
|-----------------------------------------------------|---------------------------------|
| “given that”                                        | Conditional probability         |
| “reverse the condition”                             | Bayes’ rule                     |
| “best parameter from data”                          | MLE                             |
| “best parameter with prior”                         | MAP                             |
| “average over posterior”                            | Full Bayes / posterior mean     |
| “uncertainty of variable”                           | Entropy                         |
| “uncertainty left after knowing X”                  | Conditional entropy             |
| “shared information”                                | Mutual Information              |
| “best decision-tree split”                          | Largest Information Gain        |
| “true error with confidence”                        | Test Set Bound                  |
| “training-set certificate / prior over classifiers” | Occam Bound                     |
| “average estimate vs truth”                         | Bias                            |
| “estimates spread across datasets”                  | Variance                        |
| “total squared estimator error”                     | MSE                             |
| “write BN joint”                                    | Product over node given parents |
| “is A independent of B given C?”                    | D-separation                    |
| “unobserved variable”                               | Marginalise                     |
| “most likely BN assignment given evidence”          | MAP inference                   |

------------------------------------------------------------------------

# 🥊 Confusion Killers

## Probability vs Likelihood

``` text
Probability: θ fixed
Likelihood:  observed data fixed
```

## MLE vs MAP vs Posterior Mean

``` text
MLE            → likelihood peak
MAP            → posterior peak
Posterior mean → posterior average
```

## Logistic Regression vs Naive Bayes

``` text
Logistic → P(Y|X)
Naive Bayes → P(X|Y) and P(Y)
```

## Self-information vs Entropy

``` text
One outcome → self-information
Whole distribution average → entropy
```

## Entropy vs Conditional Entropy vs MI

``` text
H(Y)       → uncertainty before
H(Y|X)     → uncertainty left
I(X;Y)     → uncertainty removed
```

## Bias vs Variance

``` text
Bias     → wrong centre
Variance → scattered estimates
```

## Chain/Fork vs Collider

``` text
Chain/Fork:
observe middle → block

Collider:
unobserved middle → blocked
observe collider/descendant → can open
```

## MAP estimation vs MAP inference

``` text
Week 4 → choose parameter
Week 5 → choose query assignment
```

------------------------------------------------------------------------

# 🚨 Top Exam Traps Across Weeks 1–5

1.  Using $P(A|B)$ when the question asks $P(B|A)$.
2.  Forgetting that Naive Bayes independence is **conditional on the
    class**.
3.  Treating $\theta^Tx$ as logistic probability instead of log-odds.
4.  Forgetting weights when calculating conditional entropy after a tree
    split.
5.  Thinking entropy can always be compared from one probability only.
6.  Saying KL is symmetric.
7.  Using $\delta=0.99$ for 99% confidence instead of $0.01$.
8.  Applying the Test Set Bound directly to training error.
9.  Mixing MLE, MAP and posterior mean formulas.
10. Forgetting to square bias in MSE.
11. Blocking one BN path and declaring independence without checking the
    others.
12. Treating a collider like a chain.
13. Ignoring hidden variables instead of marginalising them.
14. Summing over a variable that the query/evidence already fixed.
15. Counting both binary probabilities in one CPT row as two free
    parameters.

------------------------------------------------------------------------

# 🧪 FINAL 80/20 MOCK EXAM

Do this without notes.

## Q1 — Bayes

A disease has prior probability $0.02$.

$$
P(+|D)=0.95
$$

$$
P(+|\neg D)=0.08
$$

Write the expression for:

$$
P(D|+)
$$

and explain why the prior matters.

<details>
<summary>
✅ Answer
</summary>

$$
P(D|+)
=
\frac{0.95(0.02)}
{0.95(0.02)+0.08(0.98)}
$$

The prior matters because a rare disease can still have a low posterior
probability even when the test is fairly accurate.

</details>

------------------------------------------------------------------------

## Q2 — Likelihood / MLE

A Bernoulli experiment gives 18 successes in 30 trials.

1.  Write the likelihood up to factors independent of $\theta$.
2.  Give the MLE.
3.  Explain likelihood vs probability.

<details>
<summary>
✅ Answer
</summary>

$$
L(\theta)\propto\theta^{18}(1-\theta)^{12}
$$

$$
\hat\theta_{MLE}=18/30=0.6
$$

Probability fixes $\theta$ and varies possible data; likelihood fixes
observed data and varies $\theta$.

</details>

------------------------------------------------------------------------

## Q3 — Logistic Regression

Explain these four lines:

$$
p_i=\sigma(\theta^Tx_i)
$$

$$
J(\theta)
=
-\sum_i[y_i\log p_i+(1-y_i)\log(1-p_i)]
$$

$$
\nabla J
=
\sum_i(p_i-y_i)x_i
$$

$$
\theta_{t+1}
=
\theta_t-\eta\nabla J
$$

<details>
<summary>
✅ Answer
</summary>

The first gives predicted class-1 probability. The second is Bernoulli
negative log-likelihood / logistic cross-entropy loss. The third is its
gradient. The fourth is gradient descent used to reduce the loss.

</details>

------------------------------------------------------------------------

## Q4 — Naive Bayes

Why is:

$$
P(x_1,x_2,x_3|C)
=
P(x_1|C)P(x_2|C)P(x_3|C)
$$

called “naive”?

What happens if one factor is zero?

<details>
<summary>
✅ Answer
</summary>

It assumes features are conditionally independent given the class. One
zero factor makes the entire product zero, motivating smoothing.

</details>

------------------------------------------------------------------------

## Q5 — Information Theory

A feature $X_1$ predicts $Y$ perfectly.

A feature $X_2$ is independent of $Y$.

What can you say about:

$$
I(X_1;Y)
$$

and:

$$
I(X_2;Y)
$$

?

<details>
<summary>
✅ Answer
</summary>

$I(X_2;Y)=0$ because of independence.

$X_1$ has maximal information about $Y$ relative to this setting; if $Y$
is completely determined by $X_1$, then $H(Y|X_1)=0$, so
$I(X_1;Y)=H(Y)$.

</details>

------------------------------------------------------------------------

## Q6 — Decision Tree

Why does the best information-gain split minimise uncertainty after the
split?

<details>
<summary>
✅ Answer
</summary>

Because:

$$
IG(Y,X)=H(Y)-H(Y|X)
$$

For fixed $H(Y)$, maximising IG is equivalent to minimising $H(Y|X)$.

</details>

------------------------------------------------------------------------

## Q7 — Test Set Bound

A fixed classifier has:

$$
\hat c_S=0.03
$$

on an independent test set of size:

$$
n=1000
$$

Write the 99% confidence upper-bound expression.

<details>
<summary>
✅ Answer
</summary>

99% confidence means $\delta=0.01$.

$$
c_D
\le
0.03
+
\sqrt{
\frac{\ln(100)}
{2000}
}
$$

</details>

------------------------------------------------------------------------

## Q8 — Occam

Why does the Occam bound contain:

$$
\log\frac1{P(c)}
$$

?

<details>
<summary>
✅ Answer
</summary>

It is the self-information / complexity of classifier $c$ under the
prior bet. A classifier with larger prior probability receives a tighter
failure budget and a smaller complexity term.

</details>

------------------------------------------------------------------------

## Q9 — Bayesian Estimation

Data:

$$
n=10,\quad S=7
$$

Prior:

$$
Beta(2,2)
$$

Give:

- posterior;
- MLE;
- MAP;
- posterior mean.

<details>
<summary>
✅ Answer
</summary>

Posterior:

$$
Beta(9,5)
$$

MLE:

$$
7/10=0.7
$$

MAP:

$$
\frac{7+2-1}{10+2+2-2}
=
\frac8{12}
$$

Posterior mean:

$$
\frac{7+2}{10+2+2}
=
\frac9{14}
$$

</details>

------------------------------------------------------------------------

## Q10 — Regularisation

Complete:

``` text
Gaussian prior → ?
Laplace prior  → ?
```

What happens when Gaussian prior variance $\tau^2$ becomes smaller?

<details>
<summary>
✅ Answer
</summary>

Gaussian → L2.

Laplace → L1.

Smaller $\tau^2$ concentrates the prior more strongly around zero and
increases the L2 penalty strength.

</details>

------------------------------------------------------------------------

## Q11 — Bias–Variance

Explain:

$$
MSE=Bias^2+Variance
$$

without using the formula words “bias” or “variance.”

<details>
<summary>
✅ Answer
</summary>

Total expected squared estimation error is the squared systematic shift
of the average estimate from truth plus the amount estimates fluctuate
across repeated datasets.

</details>

------------------------------------------------------------------------

## Q12 — BN Factorisation

Graph:

``` text
A → B
A → C
B → D
C → D
```

Write the joint.

<details>
<summary>
✅ Answer
</summary>

$$
P(A,B,C,D)
=
P(A)P(B|A)P(C|A)P(D|B,C)
$$

</details>

------------------------------------------------------------------------

## Q13 — D-Separation

For:

``` text
A → B
A → C
B → D
C → D
D → E
```

Is:

$$
A\perp D\mid B
$$

true?

<details>
<summary>
✅ Answer
</summary>

No.

Conditioning on $B$ blocks:

$$
A\to B\to D
$$

but:

$$
A\to C\to D
$$

remains open.

Independence requires **all** paths to be blocked.

</details>

------------------------------------------------------------------------

## Q14 — Marginalisation

For:

``` text
A → B → C
```

write:

$$
P(A=1,C=1)
$$

when $B$ is hidden.

<details>
<summary>
✅ Answer
</summary>

$$
P(A=1,C=1)
=
P(A=1,B=0,C=1)
+
P(A=1,B=1,C=1)
$$

</details>

------------------------------------------------------------------------

## Q15 — Full Connection Question

Explain this chain:

``` text
Probability
→ Likelihood
→ MLE
→ Bayesian MAP
→ Bias–Variance
```

<details>
<summary>
✅ Answer
</summary>

Probability defines how data are generated under parameters. Likelihood
views observed data as evidence about parameters. MLE chooses the
parameter maximising likelihood. MAP adds a prior and chooses the
posterior mode. Bias–variance then studies how estimators such as MLE
and MAP behave across repeated datasets.

</details>

------------------------------------------------------------------------

# 🏆 Mastery Checklist

Tick only if you can explain it **without notes**.

## Week 1

- [ ] Conditional probability
- [ ] Product rule
- [ ] Law of Total Probability
- [ ] Bayes’ rule
- [ ] Independence / conditional independence
- [ ] PMF / PDF / CDF
- [ ] Joint / marginal / conditional distributions
- [ ] Expectation / variance
- [ ] Likelihood vs probability
- [ ] MLE / log-likelihood / NLL
- [ ] Logistic regression probabilistic meaning
- [ ] Logistic gradient
- [ ] Naive Bayes assumption
- [ ] Smoothing
- [ ] Estimator vs estimate

## Week 2

- [ ] Self-information
- [ ] Entropy
- [ ] Joint entropy
- [ ] Conditional entropy
- [ ] KL divergence
- [ ] Cross-entropy
- [ ] Mutual Information
- [ ] MI identities and independence meaning

## Week 3

- [ ] Decision-tree anatomy
- [ ] Gini
- [ ] Weighted conditional entropy
- [ ] Information Gain
- [ ] IG = MI
- [ ] Early stopping / pruning
- [ ] Greedy MI feature selection
- [ ] True vs observed error
- [ ] Binomial error-count idea
- [ ] Exact Test Set Bound meaning
- [ ] Simplified Test Set Bound
- [ ] Minimum test-size rearrangement
- [ ] Why test data must be independent
- [ ] Occam’s Razor Bound
- [ ] Union bound role
- [ ] Self-information complexity term

## Week 4

- [ ] Frequentist vs Bayesian viewpoint
- [ ] Prior / likelihood / evidence / posterior
- [ ] Beta–Bernoulli update
- [ ] MLE vs MAP vs posterior mean
- [ ] MAP boundary caveat
- [ ] MAP as regularisation
- [ ] Gaussian → L2
- [ ] Laplace → L1
- [ ] Full Bayesian inference
- [ ] Bayesian prediction
- [ ] Aleatoric vs epistemic
- [ ] Bias
- [ ] Variance
- [ ] MSE
- [ ] Bernoulli MLE bias/variance
- [ ] Bernoulli MAP bias/variance

## Week 5

- [ ] Curse of dimensionality
- [ ] DAG
- [ ] BN joint factorisation
- [ ] CPT
- [ ] Binary parameter counting
- [ ] Chain / fork / collider
- [ ] Local Markov property
- [ ] Markov blanket
- [ ] D-separation
- [ ] Explaining away
- [ ] CPT learning by counting / MLE
- [ ] Diagnosis vs prediction
- [ ] Evidence / query / hidden
- [ ] Exact inference
- [ ] Marginalisation
- [ ] Enumeration
- [ ] MAP inference
- [ ] Why enumeration becomes expensive

------------------------------------------------------------------------

# ⚡ Last-Night Survival Sheet

If you have almost no time, know these cold:

$$
P(A|B)=\frac{P(A\cap B)}{P(B)}
$$

$$
P(B|A)=\frac{P(A|B)P(B)}{P(A)}
$$

$$
\hat\theta_{MLE}=\arg\max_\theta p(D|\theta)
$$

$$
P(Y=1|x)=\sigma(\theta^Tx)
$$

$$
\nabla J=\sum_i(p_i-y_i)x_i
$$

$$
P(C|x)\propto P(C)\prod_jP(x_j|C)
$$

$$
H(X)=-\sum_xP(x)\log P(x)
$$

$$
I(X;Y)=H(Y)-H(Y|X)
$$

$$
IG(Y,X)=I(X;Y)
$$

$$
c_D
\le
\hat c_S+
\sqrt{\frac{\ln(1/\delta)}{2n}}
$$

$$
p(\theta|D)\propto p(D|\theta)p(\theta)
$$

$$
Beta(\alpha,\beta)
\to
Beta(\alpha+S,\beta+n-S)
$$

$$
\hat\theta_{MAP}
=
\frac{S+\alpha-1}{n+\alpha+\beta-2}
$$

$$
E[\theta|D]
=
\frac{S+\alpha}{n+\alpha+\beta}
$$

``` text
Gaussian → L2
Laplace  → L1
```

$$
Bias=E[\hat\theta]-\theta^*
$$

$$
MSE=Bias^2+Variance
$$

$$
P(X_1,\ldots,X_n)
=
\prod_iP(X_i|Parents(X_i))
$$

``` text
D-separation:
ALL paths must be blocked.
```

$$
P(X|E)
=
\alpha
\sum_Y
P(X,E,Y)
$$

------------------------------------------------------------------------

# 🎓 Final Rule

Do not ask:

> “Do I remember the formula?”

Ask:

> **“If the formula disappeared, could I explain why it has this
> shape?”**

If yes, you understand it.

If no, return to the **Big Idea**, not to blind memorisation.

------------------------------------------------------------------------

## 📚 Source Lock

This playbook is intentionally locked to the taught Weeks 1–5 lecture
material in:

- `W1-Prob.pdf`
- `W1-MLE+MLL.pdf`
- `W2-IT.pdf`
- `W3-DT.pdf`
- `W3-Bounds.pdf`
- `W4-L1.pdf`
- `W4-L2.pdf`
- `W5-L1.pdf`
- `W5-L2.pdf`

Tutorial material is used only to calibrate practice style.

The optional detailed derivation of the Beta posterior mean is not part
of the core 80/20 path; the resulting posterior-mean formula is included
because it is used in the taught comparison.
