# 🧠🎮 AI2 Weeks 1–5

> **Goal:** I am not trying to become a professor.  
> I want the **important 20%** that gives me the biggest exam return.  
> Target: **understand + apply the high-yield material well enough to
> aim around the 70% zone**.  
> This is a study target, **not a guaranteed grade**.
>
> Course content is locked to:  
> `W1-Prob` · `W1-MLE+MLL` · `W2-IT` · `W3-DT` · `W3-Bounds` · `W4-L1` ·
> `W4-L2` · `W5-L1` · `W5-L2`
>
> Tutorials are used only to keep practice at the course style/level.

------------------------------------------------------------------------

# 🚨 RULE OF THIS FILE

## We do NOT study like this ❌

> “Memorise a scary professor formula.”

## We study like this ✅

``` text
What do I see in the question?
        ↓
What does it mean?
        ↓
Which little recipe do I use?
        ↓
Plug numbers
        ↓
Answer
```

Every important “formula” is turned into a **recipe**.

------------------------------------------------------------------------

# 🧠 Memory Expert Mode

For every concept, use this 4-step memory attack:

- [ ] **1. SEE IT** — read the weird memory picture.
- [ ] **2. SAY IT** — explain the idea in one baby-simple sentence.
- [ ] **3. DO IT** — solve one tiny example.
- [ ] **4. CLOSE IT** — hide the page and recall it from memory.

## ⏱️ Fast recall schedule

``` text
Learn it now
   ↓
Recall after 10 minutes
   ↓
Recall tomorrow
   ↓
Recall 3 days later
```

Do **not** reread first.

Try to remember first. Then check.

------------------------------------------------------------------------

# 🗺️ Mission Map

- [ ] **Mission 1** — Probability basics
- [ ] **Mission 2** — Likelihood, MLE, Logistic, Naive Bayes
- [ ] **Mission 3** — Information Theory
- [ ] **Mission 4** — Decision Trees
- [ ] **Mission 5** — Confidence Bounds
- [ ] **Mission 6** — Bayesian Inference + MAP
- [ ] **Mission 7** — Bias–Variance
- [ ] **Mission 8** — Bayesian Networks: Representation
- [ ] **Mission 9** — Bayesian Networks: Inference
- [ ] **FINAL BOSS** — Mixed exam

------------------------------------------------------------------------

# 🟢 MISSION 1 — WEEK 1: Probability Foundations

## 🎯 What actually matters

By the end, you should be able to look at a question and recognise:

``` text
all possible outcomes → Sample Space
a group of outcomes   → Event
"given that"           → Conditional Probability
reverse the condition  → Bayes
nothing changes        → Independence
number from randomness → Random Variable
discrete probabilities → PMF (PMF (بـ Pـرتقالة): برتقالة مقطعة بسكين إلى شرائح متقطعة ومنفصلة عن بعضها تماماً.)
continuous density     → PDF (PDF (بـ Pـدلة): بدلة غوص ضيقة تلتصق بالجسم بـ كثافة مستمرة بلا أي فراغات هواء.   )
"up to x"              → CDF (CDF (بـ Cـلاب): كلاب شرسة تحاصرك وتمنعك من التقدم، صارخة: "قف عند هذا الحد Up to x!"   )
remove a variable      → Marginalise
average                → Expectation
spread                 → Variance
```

------------------------------------------------------------------------

## 1. Sample Space

### 👶 Baby meaning

**Sample Space = every possible outcome.**

### 🧠 Memory Hack

**Sample Space → “سمبوسة سبيس” 🥟🌌**

Imagine a giant plate of samosas.

Every possible samosa filling is on the plate.

The plate contains **EVERY possibility**.

> Sample Space = the whole plate.

### Tiny example

Roll one die.

``` text
Sample Space = {1, 2, 3, 4, 5, 6}
```

### 🎮 Micro Challenge

Roll two coins. Which is the sample space?

A. `{H, T}`  
B. `{HH, HT, TH, TT}`  
C. `{HH}`

<details>
<summary>👀 Show answer</summary>

**B**

Two coins means we need every complete two-coin outcome.

</details>

------------------------------------------------------------------------

## 2. Event

### 👶 Baby meaning

An **Event** is a group of outcomes we care about.

### 🧠 Memory Hack

**Event = حفلة صغيرة داخل Sample Space 🎉**

The Sample Space is the whole university.

The Event is one party inside it.

Example:

``` text
Die outcomes = {1,2,3,4,5,6}
Event "even" = {2,4,6}
```

### Exam trigger

If they say:

> “the event that…”

write the outcomes that satisfy it.

------------------------------------------------------------------------

## 3. Partition

### 👶 Baby meaning

A partition cuts the whole Sample Space into groups where:

``` text
No overlap
+
Nothing missing
```

### 🧠 Memory Hack

Imagine a pizza 🍕.

A proper partition:

- every piece belongs somewhere;
- two people cannot own the same bite;
- the whole pizza is covered.

### 🎮 Micro Challenge

Sample Space:

``` text
{1,2,3,4,5,6}
```

Which is a partition?

A. `{1,2}`, `{3,4}`, `{5,6}`  
B. `{1,2}`, `{2,3}`, `{4,5,6}`

<details>
<summary>👀 Answer</summary>

**A**

B repeats `2`, so the groups overlap.

</details>

------------------------------------------------------------------------

## 4. Conditional Probability

### 👶 Baby meaning

Conditional probability means:

> “I already know something happened. Now what?”

### 🧠 Memory Hack

**Conditional = كوندشن = شرط عند باب النادي 🚪**

The bouncer says:

> “Only people satisfying condition B may enter.”

Now your world is **only B**.

Inside B, you ask how much also belongs to A.

### 🛠️ READY-TO-APPLY RECIPE

If the question says:

> “Probability of A **given B**”

do this:

``` text
1. Keep only the world where B happened.
2. Count/measure cases where A and B both happen.
3. Divide:
   BOTH A and B
   ------------
   B
```

### Tiny example

Two dice are known to both be odd.

Ask: probability their sum is 10?

``` text
Step 1: Keep only odd/odd outcomes.
Step 2: Can two odd numbers add to 10? Yes.
Step 3: Count the valid cases inside the new smaller world.
```

The important skill is recognising:

> **“given” = shrink the world first.**

------------------------------------------------------------------------

## 5. Product Rule

### 👶 Baby meaning

When you want:

> A **AND** B

you can think:

``` text
chance of B
×
chance of A after B happened
```

### 🧠 Memory Hack

Imagine two locked doors 🚪🚪.

To reach the treasure:

1.  pass door B;
2.  then pass door A.

You need both.

### Exam trigger

Words like:

- AND
- both
- sequence of events

------------------------------------------------------------------------

## 6. Law of Total Probability

### 👶 Baby meaning

If something can happen through several separate routes:

> calculate every route, then add them.

### 🧠 Memory Hack

You want to reach McDonald's 🍔.

You can arrive:

- by bus;
- by car;
- by walking.

Different routes → same destination.

**Calculate each route → add.**

### 🛠️ READY-TO-APPLY RECIPE

Example style:

``` text
60% girls
40% boys

30% of girls have long hair
20% of boys have long hair
```

Want overall chance of long hair?

``` text
Girl route = 0.60 × 0.30
Boy route  = 0.40 × 0.20

Overall = Girl route + Boy route
```

That is the whole trick.

------------------------------------------------------------------------

## 7. Bayes' Rule

### 👶 Baby meaning

Bayes answers:

> “I saw the result. What probably caused it?”

### 🧠 Memory Hack

**Bayes = بائع غيّر رأيه بعد ما شاف الدليل 🧔‍♂️🛒**

Before evidence:

> “Maybe this customer is normal.”

Then the alarm screams 🚨.

Now he updates his belief.

**Old belief + new evidence → new belief.**

### Three words to know

``` text
Prior      = belief BEFORE evidence
Likelihood = how expected this evidence is if the cause is true
Posterior  = belief AFTER evidence
```

### 🛠️ READY-TO-APPLY BAYES RECIPE
الناتج = {طريق "السبب المطلوب" وحده} (÷) {كل الأرقام اللي عندك اضرب اللي مع بعض واجمعهم ع بعض}
Example:

``` text
Disease prior = 0.001
Positive if diseased = 0.99
Positive if healthy = 0.05
Healthy prior = 0.999
```

Want:

> Disease given Positive

Do this:

``` text
TOP:
disease prior × positive-if-diseased

OTHER ROUTE:
healthy prior × positive-if-healthy

BOTTOM:
TOP + OTHER ROUTE

ANSWER:
TOP ÷ BOTTOM
```

### 🚨 Trap

Do not confuse:

``` text
positive GIVEN disease
```

with:

``` text
disease GIVEN positive
```

They are different questions.

------------------------------------------------------------------------

## 8. Independence

### 👶 Baby meaning

Two things are independent if:

> knowing one does not change your belief about the other.

### 🧠 Memory Hack

Two strangers wearing headphones 🎧🎧.

One chooses pizza.

The other chooses a game.

They do not care what the other chose.

### Quick test

Ask:

> “If I learn B happened, does A change?”

If **no** → independence is possible.

------------------------------------------------------------------------

## 9. Conditional Independence

### 👶 Baby meaning

A and B may look connected.

But after we know C, the connection disappears.

### 🧠 Memory Hack

Kevin phones Alice and Bob 📞.

Both may give similar answers because **Kevin told both the same
thing**.

Once you know exactly what Kevin said:

> Alice tells you nothing extra about Bob.

That is conditional independence.

### Memory sentence

> **“Know the common reason → the two sides stop helping each other.”**

------------------------------------------------------------------------

# 🎲 Random Variables

## 10. Random Variable

### 👶 Baby meaning

A random variable turns an outcome into a number.

### 🧠 Memory Hack

Imagine a robot cashier 🤖.

You give it:

``` text
HHT
```

It returns:

``` text
2
```

because there are 2 heads.

The robot is the random variable.

------------------------------------------------------------------------

## 11. PMF

### 👶 Baby meaning

PMF tells you:

> for each discrete value, what is its probability?

### 🧠 Memory Hack

**PMF = Probability Menu For discrete values 🍔**

Menu:

``` text
X=0 → probability
X=1 → probability
X=2 → probability
...
```

All probabilities together must fill the whole menu.

------------------------------------------------------------------------

## 12. CDF

### 👶 Baby meaning

CDF asks:

> “What is the probability of X being this value OR anything below it?”

### 🧠 Memory Hack

**CDF = Cumulative = كرة ثلج تكبر ⛄**

As x moves right, the snowball collects more probability.

It never goes backwards.

### 🛠️ READY RECIPE

If asked:

> probability between `a` and `b`

and they give CDF values:

``` text
CDF at b
-
CDF at a
```

for the course's `a < X ≤ b` style.

------------------------------------------------------------------------

## 13. Bernoulli

### 👶 Baby meaning

One trial.

Only two results.

``` text
success / failure
1 / 0
heads / tails
```

### 🧠 Memory Hack

**Bernoulli = زر واحد ON/OFF 🔘**

One press.

Either 1 or 0.

------------------------------------------------------------------------

## 14. Binomial

### 👶 Baby meaning

Count how many successes happen in several independent Bernoulli trials.

### 🧠 Memory Hack

Bernoulli is **one burger** 🍔.

Binomial is a **box of burgers** 🍔🍔🍔🍔.

You count how many are “success burgers.”

### Recognise it

``` text
fixed number of trials
+
same success chance
+
independent trials
+
question asks number of successes
```

------------------------------------------------------------------------

## 15. Geometric

### 👶 Baby meaning

How long do I wait until the **first success**?

### 🧠 Memory Hack

You keep knocking on a door 🚪:

``` text
fail
fail
fail
SUCCESS!
```

Geometric = waiting time.

------------------------------------------------------------------------

## 16. PDF

### 👶 Baby meaning

PDF is for continuous variables.

It gives **density**.

Probability comes from **area**, not from one point.

### 🧠 Memory Hack

Imagine probability as Nutella spread 🍫.

The PDF tells you how thick the Nutella is.

To know how much Nutella you have:

> look at the area covered.

### 🚨 Famous trap

A PDF height can be bigger than 1.

That is okay.

It is a **density**, not a single-point probability.

------------------------------------------------------------------------

## 17. Uniform

### 👶 Baby meaning

Same density everywhere inside an interval.

### 🧠 Memory Hack

A perfectly flat table 🪵.

No location is taller than another.

------------------------------------------------------------------------

## 18. Gaussian

### 👶 Baby meaning

The famous bell shape 🔔.

- centre = mean;
- width = variance/spread.

### 🧠 Memory Hack

**Gaussian = جرس غاوسي 🔔**

Move the centre → bell moves.

Increase variance → bell gets wider.

------------------------------------------------------------------------

# 👥 Joint, Marginal, Conditional

## 19. Joint

### 👶 Baby meaning

Joint means:

> two things together.

Example:

``` text
X=1 AND Y=0
```

### 🧠 Memory Hack

**Joint = مفصل يربط عظمتين 🦴🦴**

Two variables together.

------------------------------------------------------------------------

## 20. Marginalisation

### 👶 Baby meaning

You have a table with X and Y.

You only care about X.

So:

> add over every Y.

### 🧠 Memory Hack

**Marginalise = “ارمِ Y من الصورة… بس بعد ما تجمع حقه” 🧹**

Do NOT just delete Y.

First collect all its possible routes.

### 🛠️ READY RECIPE

If a table has rows X and columns Y:

``` text
Want P(X = a)?

Find row X=a.
Add every cell across that row.
Done.
```

This idea returns BIG TIME in Week 5.

------------------------------------------------------------------------

## 21. Expectation

### 👶 Baby meaning

Expectation = long-run average / centre.

### 🧠 Memory Hack

Imagine every possible result carrying a backpack 🎒.

Inside the backpack is its probability.

To find expectation:

``` text
value × its probability
value × its probability
value × its probability
...
add everything
```

### Bernoulli shortcut

For a 0/1 Bernoulli:

> expectation is simply the success probability.

------------------------------------------------------------------------

## 22. Variance

### 👶 Baby meaning

Variance tells you how spread out values are around the mean.

### 🧠 Memory Hack

🎯 Target board:

- arrows close together → low variance;
- arrows everywhere → high variance.

### Important practical facts

``` text
Add a constant to every value?
→ spread does NOT change.

Multiply every value by 3?
→ variance becomes 9 times bigger.

Independent X + Y?
→ add their variances.
```

------------------------------------------------------------------------

# 🚫 LOW-PRIORITY FOR THE 70% ROUTE

Read once, do not burn revision time:

- proving probability axioms/properties;
- optional proof of conditional-independence equivalences;
- deep formal inverse-image notation;
- deriving every distribution from first principles.

The course wants fluent **use** more than reproducing those proofs.

------------------------------------------------------------------------

# 🧪 LECTURE EXAM — Probability Foundations

## Q1

A question says:

> “What is the probability of disease **given** a positive test?”

What concept should your brain shout?

<details>
<summary>Answer</summary>

**Bayes / conditional probability.**

You are reversing from observed evidence to a possible cause.

</details>

## Q2

You know:

``` text
70% use Android
30% use iPhone

20% of Android users buy an app
50% of iPhone users buy an app
```

How do you find the overall probability of buying the app?

<details>
<summary>Answer</summary>

Two routes:

``` text
Android route = 0.70 × 0.20
iPhone route  = 0.30 × 0.50

Add the two routes.
```

</details>

## Q3

What is the difference between PMF and PDF?

<details>
<summary>Answer</summary>

PMF → discrete values and actual probability at each value.

PDF → continuous density; probability comes from area over an interval.

</details>

## Q4

A hidden variable Y is not wanted. What do you usually do in a discrete
probability table?

<details>
<summary>Answer</summary>

**Sum over all values of Y.**

That is marginalisation.

</details>

## Q5

What does variance measure?

<details>
<summary>Answer</summary>

How spread out the random values are around their mean.

</details>

------------------------------------------------------------------------

# 🟢 MISSION 2 — WEEK 1: Likelihood, MLE, Logistic Regression & Naive Bayes

## 🎯 The whole lecture in one cartoon

``` text
I have data
   ↓
Which model parameter explains it best?
   ↓
Likelihood
   ↓
Pick the best parameter
   ↓
MLE
```

Then two classifiers:

``` text
Logistic Regression → directly models class from features
Naive Bayes         → models features inside each class, then uses Bayes
```

------------------------------------------------------------------------

## 1. Probability vs Likelihood

### 👶 Baby meaning

Same model.

Different question.

### 🧠 Memory Hack

**Likelihood = “لايك لي” 👍😂**

The data are sitting on a chair.

Different parameter values walk past.

The data say:

> “I LIKE this parameter more.”

### Memory sentence

``` text
Probability:
parameter fixed → imagine possible data

Likelihood:
data fixed → compare possible parameters
```

------------------------------------------------------------------------

## 2. MLE

### 👶 Baby meaning

MLE chooses the parameter that makes the observed data look most
believable.

### 🧠 Memory Hack

**MLE = Most Likable Explanation 👑**

A beauty contest for parameters.

The winner is the parameter that makes the data most likely.

### 🛠️ Bernoulli / coin READY RECIPE

If you see:

``` text
n trials
S successes
```

MLE is simply:

``` text
successes ÷ total trials
```

Example:

``` text
7 heads from 10 tosses

MLE = 7 ÷ 10 = 0.7
```

------------------------------------------------------------------------

## 3. Log-Likelihood / Negative Log-Likelihood

### 👶 Baby meaning

We use logs because a huge multiplication becomes an easier addition.

### 🧠 Memory Hack

Imagine 100 tiny ants carrying probabilities 🐜🐜🐜.

Multiplying all of them is annoying.

The **LOG machine** turns the ant army into a neat line of additions.

### Know this relationship

``` text
Best likelihood
=
Best log-likelihood
=
Smallest negative log-likelihood
```

Do not memorise the professor's derivation.

Understand the direction.

------------------------------------------------------------------------

## 4. Gradient Descent

### 👶 Baby meaning

We have a badness score.

We want to make it smaller.

So we move downhill.

### 🧠 Memory Hack

A fat ball on a mountain 🏔️⚽.

Every step:

``` text
look at downhill direction
↓
take a small step downhill
↓
repeat
```

### Two words

``` text
Gradient      = direction/slope
Learning rate = step size
```

### 🚨 Trap

A step that is too huge can jump around.

A tiny step can be slow.

------------------------------------------------------------------------

# 🤖 Logistic Regression

## 5. What does it do?

### 👶 Baby meaning

It takes a linear score and turns it into a probability between 0 and 1.

### 🧠 Memory Hack

Imagine a **SIGMOID WATER SLIDE** 🛝.

At the top you throw in any score:

``` text
-100
-2
0
3
900
```

At the bottom the slide forces it into:

``` text
0 to 1
```

That output is a class probability.

### Memory picture

``` text
features
   ↓
weighted score
   ↓
sigmoid slide 🛝
   ↓
probability of class 1
```

### 🚨 Important

The linear score itself is **not** the probability.

The sigmoid converts it.

------------------------------------------------------------------------

## 6. Logistic Regression training

### 👶 Baby meaning

The model predicts probabilities.

We compare predictions with real labels.

Bad predictions get punished.

Gradient descent changes the weights to reduce that punishment.

### 🛠️ READY-TO-APPLY THINKING

If the exam gives a gradient value:

``` text
current weight = 2.0
learning rate = 0.1
gradient = 3
```

Do:

``` text
step amount = 0.1 × 3 = 0.3
new weight = 2.0 - 0.3 = 1.7
```

That is the update idea.

### 🧠 Memory Hack

**Gradient Descent = امشِ عكس السهم الغاضب 😡⬇️**

Gradient points toward increasing cost.

So you step the other way.

------------------------------------------------------------------------

## 7. Discriminative

Logistic Regression directly learns:

> “Given these features, what class is likely?”

### 🧠 Memory Hack

**Discriminative = detective points directly at the suspect 🕵️👉**

Features → Class.

------------------------------------------------------------------------

# 🧙 Naive Bayes

## 8. The idea

### 👶 Baby meaning

Naive Bayes asks:

> “If this were class C, how likely would these features be?”

Then it compares classes.

### 🧠 Memory Hack

**Naive = نايف المسكين 😂**

Naif believes:

> “Once I know the class, the features do not secretly talk to each
> other.”

That is the **naive assumption**.

### Correct academic sentence

> Features are **conditionally independent given the class**.

Not simply “features are independent.”

------------------------------------------------------------------------

## 9. Naive Bayes classification

### 🛠️ READY-TO-APPLY RECIPE

For each possible class:

``` text
Class score
=
class prior
×
probability of feature 1 inside that class
×
probability of feature 2 inside that class
×
...
```

Then:

``` text
largest score wins
```

### Example

``` text
Class Y=1:
prior = 0.4
feature1 = 0.8
feature2 = 0.7

score = 0.4 × 0.8 × 0.7 = 0.224
```

Other class:

``` text
prior = 0.6
feature1 = 0.3
feature2 = 0.2

score = 0.6 × 0.3 × 0.2 = 0.036
```

Winner:

``` text
0.224 > 0.036
→ predict Y=1
```

You do not need to normalise if the question only asks which class wins.

------------------------------------------------------------------------

## 10. Training Naive Bayes

### 👶 Baby meaning

Mostly counting.

### 🛠️ READY RECIPE

Class prior:

``` text
number of training examples in class
÷
all training examples
```

Feature probability inside class:

``` text
count of feature value inside that class
÷
number of examples in that class
```

------------------------------------------------------------------------

## 11. Smoothing

### Problem

One unseen feature gives:

``` text
probability = 0
```

Then the whole multiplication dies:

``` text
anything × 0 = 0 💀
```

### 🧠 Memory Hack

**Smoothing = رش زيت على الصفر 🛢️😂**

The zero is stuck.

Smoothing puts a tiny positive cushion under it.

### What to remember

> Smoothing prevents unseen categorical events from receiving zero
> probability.

For the 70% route, understand the purpose first.

------------------------------------------------------------------------

## 12. Generative vs Discriminative

### 🧠 Memory Movie

**Logistic detective 🕵️**

``` text
features → class
```

**Naive Bayes movie director 🎬**

It imagines:

``` text
class → what features would this class generate?
```

Then uses Bayes to go back to the class.

------------------------------------------------------------------------

## 13. Estimator vs Estimate

### 🧠 Memory Hack

**Estimator = recipe card 🍳**  
**Estimate = cooked meal 🍝**

Estimator:

> the rule.

Estimate:

> the number you got this time.

This matters later in Bias–Variance.

------------------------------------------------------------------------

# 🚫 LOW-PRIORITY FOR THE 70% ROUTE

Do not spend your best time on:

- deriving the sigmoid algebra from log-odds;
- deriving the full logistic gradient line by line;
- first-order optimisation proofs;
- saddle-point theory beyond recognising the idea.

Know what each thing **does** and how the update is used.

------------------------------------------------------------------------

# 🧪 LECTURE EXAM — Likelihood & Classification

## Q1

You toss a coin 20 times and see 14 heads.

What is the MLE?

<details>
<summary>Answer</summary>

``` text
successes ÷ total
= 14 ÷ 20
= 0.7
```

</details>

## Q2

What is the difference between probability and likelihood?

<details>
<summary>Answer</summary>

Probability: parameter fixed, possible data vary.

Likelihood: observed data fixed, parameter varies.

</details>

## Q3

What does sigmoid do?

<details>
<summary>Answer</summary>

Turns the linear score into a probability between 0 and 1.

</details>

## Q4

What exactly is “naive” in Naive Bayes?

<details>
<summary>Answer</summary>

It assumes features are conditionally independent **given the class**.

</details>

## Q5

Why use smoothing?

<details>
<summary>Answer</summary>

To stop an unseen categorical event from getting probability zero and
killing the whole class score.

</details>

------------------------------------------------------------------------

# 🟢 MISSION 3 — WEEK 2: Information Theory

## 🎯 The whole lecture in one picture

Imagine a dark room 😱.

``` text
Surprise of ONE event        → Self-Information
Average uncertainty          → Entropy
Uncertainty of TWO together  → Joint Entropy
Uncertainty left after clue  → Conditional Entropy
Difference between models    → KL
Wrong prediction cost        → Cross-Entropy
Shared useful information    → Mutual Information
```

------------------------------------------------------------------------

## 1. Self-Information

### 👶 Baby meaning

Rare event = more surprising = more information.

### 🧠 Memory Hack

You walk into class.

Professor says:

> “Today is Wednesday.”

😐 No surprise.

Then professor says:

> “A giraffe is taking the exam.” 🦒📝

Your brain screams.

Rare event → BIG information.

### 🛠️ READY RECIPE

If they give probability `p` and ask self-information:

``` text
1. Take log base 2 of p.
2. Change the sign.
3. Unit = bits.
```

You mainly need the intuition:

``` text
smaller probability
→ bigger surprise
```

------------------------------------------------------------------------

## 2. Entropy

### 👶 Baby meaning

Entropy = average uncertainty of a random variable.

### 🧠 Memory Hack

**Entropy = غرفة أطفال بعد حفلة 🎈🧸🍕**

Everything is everywhere.

More chaos → higher entropy.

Very predictable room → low entropy.

### Important intuition

Fair coin:

``` text
50 / 50
→ hardest to predict
→ high entropy
```

Very biased coin:

``` text
99 / 1
→ easy to predict
→ low entropy
```

### 🛠️ READY ENTROPY RECIPE

For a discrete variable:

``` text
1. Turn counts into probabilities.
2. For each probability p:
      calculate p × log2(p)
3. Add all results.
4. Flip the sign.
```

### Tiny example

Fair coin:

``` text
p = 0.5 and 0.5

Do:
0.5 × log2(0.5)
+
0.5 × log2(0.5)

Then flip sign.

Answer = 1 bit.
```

### 🚨 Trap

You cannot usually compare two general entropies using only their single
most likely outcome.

Entropy cares about the **whole distribution**.

------------------------------------------------------------------------

## 3. Joint Entropy

### 👶 Baby meaning

Uncertainty in X and Y **together**.

### 🧠 Memory Hack

Two mystery boxes taped together 📦📦.

How uncertain are you about the pair?

------------------------------------------------------------------------

## 4. Conditional Entropy

### 👶 Baby meaning

How much uncertainty is still left after you receive a clue?

### 🧠 Memory Hack

You are playing Guess Who 🕵️.

Before clue:

> 20 possible people.

After clue:

> “The person wears glasses.”

Now only 6 remain.

Conditional entropy = **confusion still alive after the clue**.

### 🛠️ READY RECIPE

If they already give:

``` text
Joint Entropy
Entropy of the known variable
```

then:

``` text
uncertainty left
=
joint uncertainty
-
uncertainty of what you already know
```

Use the direction carefully.

------------------------------------------------------------------------

## 5. KL Divergence

### 👶 Baby meaning

KL tells you how different one probability distribution looks from
another.

### 🧠 Memory Hack

**KL = كيلو ليمون 🍋😂**

You have two lemonade recipes:

``` text
Recipe P
Recipe Q
```

You ask:

> “How painful is it to pretend Q is P?”

Important:

``` text
P compared to Q
is not generally the same as
Q compared to P
```

### What to remember

``` text
same distributions → KL = 0
KL is never negative
direction matters
```

### 🚨 Trap

KL is **not symmetric**.

------------------------------------------------------------------------

## 6. Cross-Entropy

### 👶 Baby meaning

Cross-entropy punishes a model when its predicted probabilities disagree
with the real outcome distribution.

### 🧠 Memory Hack

A teacher with a giant red pen 🖊️🔴.

Confident and correct?

> tiny punishment.

Confident and wrong?

> HUGE angry red mark.

### Connection you should know

Logistic Regression's familiar loss is a cross-entropy /
negative-log-likelihood idea.

Do not derive it.

Just know the connection.

------------------------------------------------------------------------

## 7. Mutual Information — MI

### 👶 Baby meaning

MI asks:

> “How useful is knowing X for understanding Y?”

### 🧠 Memory Hack

**MI = “Me & You share a secret” 🤫**

If X knows a lot about Y:

> big shared secret → high MI.

If X knows nothing about Y:

> no shared secret → MI = 0.

### Most important facts

``` text
Independent X and Y → MI = 0

More useful relationship → larger MI

A variable with itself → all of its own uncertainty is shared
```

### 🛠️ READY RECIPE USING ENTROPY

If they give:

``` text
uncertainty of Y before X
uncertainty of Y after knowing X
```

then:

``` text
Mutual Information
=
uncertainty before
-
uncertainty left after X
```

That same idea becomes **Information Gain** next week.

------------------------------------------------------------------------

# 🧠 Week 2 Super-Memory Chain

``` text
Rare event
→ Surprise

Average surprise
→ Entropy

Get a clue
→ Conditional Entropy goes down

How much uncertainty disappeared?
→ Mutual Information
```

------------------------------------------------------------------------

# 🚫 LOW-PRIORITY FOR THE 70% ROUTE

Do not spend too long deriving:

- all equivalent MI identities;
- KL algebra;
- cross-entropy algebra;
- log-odds/self-information derivation.

Know meanings, properties, and how to recognise the right quantity.

------------------------------------------------------------------------

# 🧪 LECTURE EXAM — Information Theory

## Q1

Which event has more self-information?

A. probability 0.9  
B. probability 0.01

<details>
<summary>Answer</summary>

**B.**

Rare events are more surprising, so they carry more self-information.

</details>

## Q2

Which coin has higher entropy?

A. 50% heads  
B. 99% heads

<details>
<summary>Answer</summary>

**A.**

50/50 is harder to predict.

</details>

## Q3

X and Y are independent. What is their Mutual Information?

<details>
<summary>Answer</summary>

**0.**

Knowing X gives no information about Y.

</details>

## Q4

Is KL symmetric?

<details>
<summary>Answer</summary>

No.

Direction matters.

</details>

## Q5

Y has uncertainty 1 bit before seeing X, and 0.3 bits remain after
seeing X.

How much information did X give about Y?

<details>
<summary>Answer</summary>

``` text
1 - 0.3 = 0.7 bits
```

That is the MI / information-gain idea.

</details>

------------------------------------------------------------------------

# 🟢 MISSION 4 — WEEK 3: Decision Trees

## 🎯 The whole lecture

A Decision Tree is a game of:

> “Which question should I ask first to make the labels less messy?”

------------------------------------------------------------------------

## 1. Tree anatomy

### 🧠 Memory Hack

Imagine a talking tree 🌳.

``` text
Node   = asks a question
Branch = answer/path
Leaf   = final prediction
```

### Two types

``` text
Classification Tree → predicts a category
Regression Tree     → predicts a continuous number
```

------------------------------------------------------------------------

## 2. How a tree grows

### 👶 Baby version

``` text
1. Try possible features.
2. Measure how clean each split becomes.
3. Pick the best one.
4. Repeat inside each branch.
5. Stop before the tree becomes silly.
```

------------------------------------------------------------------------

## 3. Gini Impurity

### 👶 Baby meaning

Gini measures how mixed a node is.

### 🧠 Memory Hack

**Gini = جني المارد 🧞**

The genie hates mixed socks.

A box containing only red socks:

> clean → low impurity.

A messy red/blue mix:

> higher impurity.

For the 70% route:

> know **lower impurity = cleaner node**.

------------------------------------------------------------------------

## 4. Information Gain

### 👶 Baby meaning

Information Gain asks:

> “How much confusion did this split remove?”

### 🧠 Memory Hack

Before split: messy bedroom 🧸👕🍕.

After split: clothes in one box, toys in another.

**Mess removed = Information Gain.**

### 🛠️ READY-TO-APPLY RECIPE

If asked to compare a feature:

``` text
STEP 1
Calculate entropy BEFORE the split.

STEP 2
For every branch:
- calculate branch entropy
- multiply it by:
  branch size ÷ total size

STEP 3
Add the weighted branch entropies.
This is the mess AFTER the split.

STEP 4
Information Gain =
before mess - after mess

STEP 5
Largest Information Gain wins.
```

### 🚨 Trap

Do NOT just average branch entropies equally.

Weight them by branch size.

------------------------------------------------------------------------

## 5. Information Gain = Mutual Information idea

### 👶 Baby meaning

Both ask:

> “How much does feature X tell us about label Y?”

### 🧠 Memory Hack

Week 2 MI wears a tree costume in Week 3 🌳😂.

Same idea.

New job.

------------------------------------------------------------------------

## 6. Recursive splitting

One split is rarely enough.

After the root:

> repeat the same game inside each branch.

### 🧠 Memory Hack

Tree says:

> “Again. Again. Again.” 🌳🔁

------------------------------------------------------------------------

## 7. Overfitting

### 👶 Baby meaning

The tree memorises training details instead of learning useful patterns.

### 🧠 Memory Hack

A student memorises:

> “Question 3 answer is B.”

But the professor changes the numbers.

Student dies 💀.

That is overfitting.

### Two protections from the lecture

``` text
Early stopping → stop tree growth early
Post-pruning  → grow it, then cut useless branches ✂️🌳
```

------------------------------------------------------------------------

## 8. Tree limitations

Remember three:

### Unstable

Small data change → tree may change a lot.

### Greedy

Chooses the best move **now**.

Does not search every possible future tree.

### Can be less accurate

Single trees may lose to stronger models/ensembles.

------------------------------------------------------------------------

## 9. MI Feature Selection

### 👶 Baby meaning

Before training, choose useful features.

A good feature should:

``` text
tell me a lot about the target
AND
not repeat information I already selected
```

### 🧠 Memory Hack

You are building an Avengers team 🦸.

You want:

> powerful heroes.

But you do NOT want 10 identical Spider-Men.

Useful + not redundant.

------------------------------------------------------------------------

# 🧪 LECTURE EXAM — Decision Trees

Suppose 10 patients:

``` text
5 disease
5 healthy
```

Feature A splits them:

``` text
A=0: 4 patients → 3 disease, 1 healthy
A=1: 6 patients → 2 disease, 4 healthy
```

## Q1

What do you calculate first?

<details>
<summary>Answer</summary>

Entropy of the target **before** the split.

Because labels are 5/5, the starting entropy is 1 bit.

</details>

## Q2

How do you calculate the “after split” uncertainty?

<details>
<summary>Answer</summary>

Calculate entropy inside each branch.

Then weight:

``` text
branch A=0 entropy × 4/10
+
branch A=1 entropy × 6/10
```

</details>

## Q3

Which feature does a decision tree prefer?

<details>
<summary>Answer</summary>

The feature with the **largest Information Gain**.

</details>

## Q4

Name two anti-overfitting methods.

<details>
<summary>Answer</summary>

Early stopping and post-pruning.

</details>

------------------------------------------------------------------------

# 🟢 MISSION 5 — WEEK 3: Confidence Bounds

## 🎯 Why this exists

You test a classifier and see:

``` text
Test Error = 5%
```

But the universe asks:

> “Okay… what about the TRUE error on future data?”

Bounds give a high-confidence safety ceiling.

------------------------------------------------------------------------

## 1. Observed Error vs True Error

### 🧠 Memory Hack

Observed error = **one photo** 📸.

True error = **the whole movie** 🎬.

The photo is what you saw on your sample.

The movie is how the classifier really behaves in the population.

------------------------------------------------------------------------

## 2. Test Set Bound

### 👶 Baby meaning

For a classifier that is already fixed:

> use a fresh independent test set to build a confidence ceiling for
> true error.

### 🧠 Memory Hack

A security guard 🛡️ stands above your test error.

He adds a safety helmet:

``` text
Observed error
+
confidence safety margin
```

### 🚨 Conditions

Use the simple test-set recipe when:

``` text
classifier is already fixed
+
test set is independent
+
samples are i.i.d.
```

------------------------------------------------------------------------

## 3. δ — the tiny failure budget

### 🧠 Memory Hack

**Delta = دلتا الصغيرة تهرب من الثقة 🏃‍♀️**

If confidence is:

``` text
95%
```

then failure allowance is:

``` text
5% = 0.05
```

If confidence is:

``` text
99%
```

then:

``` text
δ = 0.01
```

### 🚨 Huge exam trap

99% confidence does **NOT** mean δ = 0.99.

------------------------------------------------------------------------

## 4. Test Set Bound — READY CALCULATOR RECIPE

If they give:

``` text
observed test error
test size n
confidence
```

do this:

``` text
1. δ = 1 - confidence

2. Calculate:
   ln(1 ÷ δ)

3. Divide that by:
   2 × n

4. Square-root the result.

5. Add it to observed test error.

6. Your sentence:
   "With [confidence]% confidence,
    true error is at most [answer]."
```

### Tiny example

``` text
Observed error = 0.03
n = 1000
Confidence = 99%
```

Do:

``` text
δ = 0.01

ln(1/0.01) = ln(100)

ln(100) ÷ 2000

square root

add 0.03
```

Result is about:

``` text
0.078
```

So the ceiling is about **7.8%**.

------------------------------------------------------------------------

## 5. What changes the bound?

### Bigger test set

``` text
n ↑
→ safety margin ↓
→ tighter bound
```

### Higher confidence

``` text
confidence ↑
→ δ ↓
→ safety margin ↑
→ looser/wider bound
```

### 🧠 Memory Hack

Want to be **more sure**?

The guard wears a **bigger helmet** 🪖.

------------------------------------------------------------------------

## 6. Find minimum test size

### 🛠️ READY RECIPE

Question style:

``` text
Observed error = 0.10
I want true error ≤ 0.15
Confidence = 95%
Find minimum n.
```

Do:

``` text
1. Allowed gap:
   0.15 - 0.10 = 0.05

2. δ:
   1 - 0.95 = 0.05

3. Calculate:
   ln(1/δ)

4. Calculate:
   2 × (allowed gap)^2

5. Divide:
   step 3 ÷ step 4

6. Round UP.
```

### Memory

> “minimum sample size” → your final answer should look like `n ≥ ...`

------------------------------------------------------------------------

## 7. Why NOT use the same simple bound on training error?

### 👶 Baby meaning

Because the classifier has already seen the training set.

It may have adapted to it.

### 🧠 Memory Hack

Training set is the teacher's leaked answer sheet 📄👀.

You cannot use performance on the leaked sheet as if it were a fresh
fair test.

------------------------------------------------------------------------

## 8. Exact Binomial Bound — what you need for 70%

The lecture has a tighter exact Binomial version.

For this route, know the **idea**:

``` text
Count test mistakes.
Pretend different true-error rates are possible.
Ask:
"Would seeing this few mistakes still be believable?"
Keep the largest true-error rate that is still believable at the chosen δ.
```

Numerical methods can calculate the tight version.

### 🧠 Memory Hack

A lineup of suspects 👮.

Each suspect is a possible true error.

You eliminate the ones that make your observed result ridiculously
unlikely.

------------------------------------------------------------------------

# ✂️ Occam's Razor Bound

## 9. Why Occam?

The test-set story used a fixed classifier and fresh test data.

Occam gives a training-set style guarantee over a countable set of
candidate classifiers using a prior “bet”.

### 🧠 Memory Hack

**Occam = حلاق أوكام ✂️🧔**

He sees two models.

One is a simple haircut.

One has 900 spikes, glitter, antennas and Wi-Fi.

He says:

> “I trust simpler / less surprising candidates more.”

------------------------------------------------------------------------

## 10. Prior bet over classifiers

Before seeing training data:

> assign a prior probability to candidate classifiers.

A classifier you considered more plausible gets a better/tighter
complexity contribution.

### Memory link to Week 2

Low prior probability:

``` text
more surprising
→ more self-information
→ bigger complexity penalty
```

------------------------------------------------------------------------

## 11. Occam — READY CALCULATOR RECIPE

If the question gives:

``` text
training error
n
confidence
prior probability P(c) of the chosen classifier
```

do:

``` text
1. δ = 1 - confidence

2. Classifier surprise:
   ln(1 ÷ P(c))

3. Confidence surprise:
   ln(1 ÷ δ)

4. Add steps 2 and 3.

5. Divide by:
   2 × n

6. Square root.

7. Add training error.
```

That is the practical corollary route.

------------------------------------------------------------------------

## 12. Union Bound

### 👶 Baby meaning

If many bad things could happen:

> total chance that ANY bad thing happens is no more than adding their
> individual risk budgets.

### 🧠 Memory Hack

100 naughty children 😈.

Each has a tiny “trouble budget.”

Teacher adds all trouble budgets to control the whole class.

That is the union-bound idea.

------------------------------------------------------------------------

# 🚫 LOW-PRIORITY FOR THE 70% ROUTE

Do not spend your best time on:

- proving the exact Binomial theorem;
- reproducing the Occam proof;
- deriving the union bound;
- paper/reference details.

Know:

``` text
when each bound applies
what δ means
how n/confidence affect the margin
how to run the calculator recipe
```

------------------------------------------------------------------------

# 🧪 LECTURE EXAM — Bounds

## Q1

A classifier was trained already.

You test it on a fresh independent test set.

Which bound is the natural first thought?

<details>
<summary>Answer</summary>

Test Set Bound.

</details>

## Q2

Confidence = 95%.

What is δ?

<details>
<summary>Answer</summary>

``` text
δ = 0.05
```

</details>

## Q3

If test size grows, what happens to the uncertainty margin?

<details>
<summary>Answer</summary>

It gets smaller.

The bound becomes tighter.

</details>

## Q4

Why can we not blindly use the same simple test-set argument on training
error?

<details>
<summary>Answer</summary>

Because the classifier depends on the training sample, so the error
indicators are not playing the same fresh independent-test role.

</details>

## Q5

What is the memory meaning of Occam's complexity term?

<details>
<summary>Answer</summary>

A classifier that had low prior probability is more surprising, so it
receives a larger complexity penalty.

</details>

------------------------------------------------------------------------

# 🟢 MISSION 6 — WEEK 4: Bayesian Inference & MAP

## 🎯 The whole lecture

``` text
MLE:
data only
→ one best number

Bayes:
prior belief
+
data
→ posterior distribution
```

------------------------------------------------------------------------

## 1. Prior, Likelihood, Posterior

### 🧠 Memory Movie

A detective enters a room 🕵️.

### Prior

Before looking:

> “I think suspect A is probably guilty.”

### Likelihood

He sees fingerprints.

He asks:

> “How expected are these fingerprints if A is guilty?”

### Posterior

After seeing evidence:

> updated belief.

### Memory sentence

``` text
PRIOR = before
POSTERIOR = after
```

### 🧠 Arabic sound hook

**Posterior = بوست** 📱

You make the “post” **after** the event happened.

Posterior = after data.

------------------------------------------------------------------------

## 2. Evidence

### 👶 Baby meaning

Evidence is the normalising part that makes the posterior a proper
distribution.

For finding only the **best posterior point (MAP)**:

> it is the same for every candidate parameter, so it does not change
> which one wins.

------------------------------------------------------------------------

# 🪙 Beta + Bernoulli: the golden Week 4 machine

## 3. Beta prior

Beta is useful for an unknown probability between 0 and 1.

### 🧠 Memory Hack

Imagine two scoreboards:

``` text
α scoreboard → success side
β scoreboard → failure side
```

Data arrive.

You update the scoreboards.

------------------------------------------------------------------------

## 4. Posterior update

### 🛠️ READY RECIPE

Given:

``` text
Prior = Beta(α, β)
S = number of successes
F = number of failures
```

Do:

``` text
new α = old α + successes
new β = old β + failures
```

Done.

### Example

``` text
Prior = Beta(2,2)
7 heads
3 tails
```

Then:

``` text
new α = 2 + 7 = 9
new β = 2 + 3 = 5

Posterior = Beta(9,5)
```

### 🧠 Memory Hack

**Alpha eats heads 🍔**  
**Beta eats tails 🍟**

------------------------------------------------------------------------

## 5. MLE vs MAP vs Posterior Mean

This is HIGH-YIELD.

### MLE

> “Ignore prior. What did the data say?”

### MAP

> “Where is the highest point of the posterior?”

### Posterior Mean

> “What is the average of the posterior?”

### 🧠 Memory Movie

Posterior is a mountain range 🏔️.

``` text
MAP = stand on the highest peak
Mean = balance the whole mountain
MLE = mountain built from data only
```

------------------------------------------------------------------------

## 6. MLE — READY RECIPE

``` text
successes ÷ trials
```

Example:

``` text
7 ÷ 10 = 0.7
```

------------------------------------------------------------------------

## 7. MAP — READY RECIPE

For Beta prior + Bernoulli data:

``` text
TOP:
successes + α - 1

BOTTOM:
number of trials + α + β - 2

ANSWER:
TOP ÷ BOTTOM
```

Example:

``` text
S = 7
n = 10
α = 2
β = 2

TOP = 7 + 2 - 1 = 8
BOTTOM = 10 + 2 + 2 - 2 = 12

MAP = 8/12 ≈ 0.667
```

### 🚨 Tiny caveat

The lecture warns:

> this neat interior MAP recipe should not be used blindly when the
> posterior shape pushes the mode to a boundary.

For the normal exam-style examples with posterior Beta parameters above
1, the recipe works.

------------------------------------------------------------------------

## 8. Posterior Mean — READY RECIPE

``` text
TOP:
successes + α

BOTTOM:
number of trials + α + β

ANSWER:
TOP ÷ BOTTOM
```

Same example:

``` text
TOP = 7 + 2 = 9
BOTTOM = 10 + 2 + 2 = 14

Posterior mean = 9/14 ≈ 0.643
```

### 🚨 Trap

MAP:

``` text
-1 and -2 appear
```

Posterior Mean:

``` text
no -1 / -2
```

------------------------------------------------------------------------

## 9. Bayesian Prediction

For the Beta-Bernoulli coin example:

> probability of next success = posterior mean.

### 🧠 Memory Hack

Full Bayes invites **all possible θ values to vote** 🗳️.

Not just the MAP winner.

------------------------------------------------------------------------

## 10. Strong vs weak prior

### 👶 Baby meaning

A concentrated prior pulls harder.

More data makes the fixed prior matter less.

### 🧠 Memory Hack

Prior = parent holding bicycle seat 🚲.

Few data:

> parent holds strongly.

Lots of data:

> learner rides alone.

------------------------------------------------------------------------

# 🏋️ MAP and Regularisation

## 11. The big idea

MAP has:

``` text
data-fit part
+
prior penalty
```

The prior discourages parameter values it does not like.

------------------------------------------------------------------------

## 12. Gaussian prior → L2

### 🧠 Memory Hack

**Gaussian = GO SQUARE! ⬜😂**

Gaussian loves squared weights.

So:

``` text
Gaussian prior → L2
```

------------------------------------------------------------------------

## 13. Laplace prior → L1

### 🧠 Memory Hack

**Laplace = LAP = straight line 1️⃣**

Think:

``` text
absolute size
→ L1
```

So:

``` text
Laplace prior → L1
```

### Ultra-fast recall

``` text
G → 2
L → 1
```

Gaussian → L2  
Laplace → L1

------------------------------------------------------------------------

## 14. Full Bayes vs MAP

### MAP

One point.

### Full Bayes

Whole posterior.

### 🧠 Memory Hack

MAP 🗺️:

> puts one pin 📍.

Full Bayes:

> keeps the entire map.

------------------------------------------------------------------------

## 15. Aleatoric vs Epistemic

The lecture says this is useful intuition, not a deep unit.

### Aleatoric

Randomness remains even if the parameter is known.

Example:

> next coin toss.

### 🧠 Memory Hack

**Aleatoric = آلة نرد 🎲**

The machine itself is random.

### Epistemic

Uncertainty because we do not know enough.

More useful data can reduce it.

### 🧠 Memory Hack

**Epistemic = “إبغى معلومات” 📚**

------------------------------------------------------------------------

# 🚫 LOW-PRIORITY FOR THE 70% ROUTE

Do not memorise:

- Beta PDF;
- Beta normalising constant;
- posterior-mean derivation;
- second-derivative proof;
- deep uncertainty taxonomy.

The lecture explicitly treats some of these as optional / non-core.

------------------------------------------------------------------------

# 🧪 LECTURE EXAM — Bayesian Inference

A coin is tossed 20 times.

``` text
14 heads
6 tails
Prior = Beta(3,2)
```

## Q1 — Posterior

<details>
<summary>Answer</summary>

``` text
new α = 3 + 14 = 17
new β = 2 + 6 = 8

Posterior = Beta(17,8)
```

</details>

## Q2 — MLE

<details>
<summary>Answer</summary>

``` text
14 ÷ 20 = 0.7
```

</details>

## Q3 — MAP

<details>
<summary>Answer</summary>

``` text
TOP = 14 + 3 - 1 = 16
BOTTOM = 20 + 3 + 2 - 2 = 23

MAP = 16/23
```

</details>

## Q4 — Posterior Mean

<details>
<summary>Answer</summary>

``` text
TOP = 14 + 3 = 17
BOTTOM = 20 + 3 + 2 = 25

Posterior Mean = 17/25
```

</details>

## Q5

Gaussian prior gives which regularisation?

<details>
<summary>Answer</summary>

L2.

</details>

------------------------------------------------------------------------

# 🟢 MISSION 7 — WEEK 4: Bias–Variance

## 🎯 The whole lecture

Imagine repeating the same experiment many times.

Every dataset gives a new estimate.

Now ask:

``` text
Are the estimates centred correctly?
→ Bias

Are they scattered everywhere?
→ Variance
```

------------------------------------------------------------------------

## 1. Estimator is random

Before you collect the data:

> you do not know what estimate you will get.

Different samples → different estimates.

### 🧠 Memory Hack

Estimator = vending machine 🎰.

New dataset enters.

A slightly different estimate comes out.

------------------------------------------------------------------------

## 2. Bias

### 👶 Baby meaning

Bias asks:

> “If I repeat everything many times, is my average estimate shifted
> away from truth?”

### 🧠 Memory Hack

A broken compass 🧭.

Every time, it points a little too far east.

Even if readings are close together:

> the centre is wrong.

That is bias.

### 🛠️ READY RECIPE

If the question gives:

``` text
average estimate
true value
```

do:

``` text
Bias = average estimate - true value
```

------------------------------------------------------------------------

## 3. Variance of an estimator

### 👶 Baby meaning

How much estimates jump around across different datasets.

### 🧠 Memory Hack

Archery 🎯:

``` text
tight cluster → low variance
arrows everywhere → high variance
```

------------------------------------------------------------------------

## 4. MSE

### 👶 Baby meaning

MSE combines:

``` text
wrong centre
+
scatter
```

### 🛠️ READY RECIPE

If they give Bias and Variance:

``` text
1. Square the Bias.
2. Add Variance.
3. Result = MSE.
```

### 🚨 Trap

Do not forget to **square Bias**.

------------------------------------------------------------------------

## 5. MLE for Bernoulli — what to know

The lecture result:

``` text
MLE is unbiased.
```

Its variance gets smaller as sample size grows.

### 🧠 Memory Hack

More data = more arrows averaged together 🎯.

The estimate becomes more stable.

------------------------------------------------------------------------

## 6. MAP — what to know

MAP can introduce bias because the prior pulls the estimate.

But that pull can reduce variance.

### 🧠 Memory Hack

Training wheels 🚲.

They pull you away from some extreme movements.

You may be slightly biased…

…but less wobbly.

------------------------------------------------------------------------

## 7. Bias–Variance Trade-off

### 👶 Baby meaning

Sometimes accepting a little bias can reduce variance enough to improve
total MSE.

### Memory picture

``` text
MLE:
less pull
more wobble

MAP:
prior pulls
less wobble
```

Do not automatically say:

> “Unbiased is always better.”

MSE matters.

------------------------------------------------------------------------

## 8. Underfitting / Overfitting intuition

### High bias

Model too rigid / systematically wrong.

→ underfitting intuition.

### High variance

Model changes a lot with training data.

→ overfitting intuition.

The lecture keeps this part brief.

------------------------------------------------------------------------

# 🧪 LECTURE EXAM — Bias–Variance

Estimator A:

``` text
Bias = 0
Variance = 0.09
```

Estimator B:

``` text
Bias = 0.2
Variance = 0.01
```

## Q1 — MSE A

<details>
<summary>Answer</summary>

``` text
0² + 0.09 = 0.09
```

</details>

## Q2 — MSE B

<details>
<summary>Answer</summary>

``` text
0.2² + 0.01
= 0.04 + 0.01
= 0.05
```

</details>

## Q3

Which has lower MSE?

<details>
<summary>Answer</summary>

Estimator B.

Even though B is biased, its much lower variance gives lower MSE.

</details>

## Q4

What does `E[estimate]` mean in words?

<details>
<summary>Answer</summary>

The average estimate you would get if you repeatedly collected new
datasets in the same way.

</details>

------------------------------------------------------------------------

# 🟢 MISSION 8 — WEEK 5: Bayesian Networks — Representation

## 🎯 Why Bayesian Networks exist

A full joint probability table becomes HUGE.

Bayesian Networks say:

> “Let us only keep the direct dependencies we actually need.”

------------------------------------------------------------------------

## 1. Curse of Dimensionality

### 👶 Baby meaning

More variables → full joint table explodes in size.

### 🧠 Memory Hack

Every new binary switch doubles the rooms in a haunted hotel 🏨👻.

``` text
1 switch → 2 rooms
2 switches → 4 rooms
3 switches → 8 rooms
...
```

It grows very fast.

------------------------------------------------------------------------

## 2. DAG

Bayesian Network uses a:

> Directed Acyclic Graph.

### 🧠 Memory Hack

**DAG = دجاجة تمشي على الأسهم 🐔➡️**

The chicken may follow arrows forward.

But it is forbidden to walk around a directed circle and return to where
it started.

That is **acyclic**.

### Nodes and arrows

``` text
Node  → random variable
Arrow → direct probabilistic influence
```

------------------------------------------------------------------------

## 3. The most important BN skill: write the joint

### 👶 Baby rule

For **every node**:

> write the probability of that node given its parents.

Then multiply all pieces.

### 🧠 Memory Hack

Every child must introduce its parents at the door 👨‍👩‍👧.

### 🛠️ READY RECIPE

Graph:

``` text
A → B
A → C
B → D
C → D
D → E
```

Ask every node:

``` text
A parents? none
→ write P(A)

B parents? A
→ write P(B | A)

C parents? A
→ write P(C | A)

D parents? B,C
→ write P(D | B,C)

E parents? D
→ write P(E | D)
```

Then multiply those five pieces.

No scary general formula needed.

------------------------------------------------------------------------

## 4. CPT

CPT = Conditional Probability Table.

### 👶 Baby meaning

A table saying:

> for every parent situation, what are the child's probabilities?

### 🧠 Memory Hack

**CPT = Child-Parent Table 👶👨‍👩‍👧**

Not the official words 😂 — but it remembers the job.

------------------------------------------------------------------------

## 5. Parameter counting — binary nodes

### 🛠️ READY RECIPE

For a binary child:

``` text
0 binary parents → 1 free number
1 binary parent  → 2 free numbers
2 binary parents → 4 free numbers
3 binary parents → 8 free numbers
```

Just keep doubling for every extra binary parent.

### Why only one free number per row?

Because if:

``` text
P(X=1) = 0.7
```

then automatically:

``` text
P(X=0) = 0.3
```

You do not need a second independent parameter.

------------------------------------------------------------------------

## 6. Naive Bayes is a Bayesian Network

Graph:

``` text
       Class
      /  |  \
    X1  X2  X3
```

The graph says:

> features are conditionally independent once class is known.

Week 1 comes back 👋.

------------------------------------------------------------------------

# 🚦 Standard BN Structures

## 7. Chain

``` text
A → B → C
```

### Memory movie

A sends a message to B.

B sends it to C.

If you already know B:

> A gives no extra information about C through this chain.

### 🧠 Rule

Observe middle B → chain path blocks.

------------------------------------------------------------------------

## 8. Fork / Common Cause

``` text
A ← B → C
```

### Memory movie

B is a parent with two children 👨‍👧‍👦.

The children look related because they share the parent.

If you know B:

> the common reason is explained.

### 🧠 Rule

Observe middle B → fork path blocks.

------------------------------------------------------------------------

## 9. Collider / Common Effect

``` text
A → B ← C
```

### 🧠 Memory Hack

Two cars crash into B 🚗💥🚙.

Before you know anything about the crash:

> A and C can be independent.

But once you observe the crash B:

> learning about one possible cause changes how much you need the other
> cause.

### 🧠 Rule

Collider is the weird opposite:

``` text
middle NOT observed
→ path blocked

observe collider
(or its descendant)
→ path can open
```

------------------------------------------------------------------------

## 10. Explaining Away

Wet grass can be caused by:

``` text
Rain
or
Sprinkler
```

If grass is wet:

> Rain and Sprinkler become relevant to each other.

If you then confirm Rain:

> you need Sprinkler less as an explanation.

### 🧠 Memory Hack

Mom sees broken vase 🏺💥.

Two suspects:

``` text
cat
little brother
```

If camera proves cat did it:

> little brother becomes less necessary as the explanation 😂.

------------------------------------------------------------------------

## 11. Local Markov Property

### 👶 Baby meaning

Once a node knows its parents:

> it can ignore its non-descendants.

### Memory sentence

> **“Know my parents → ignore my non-descendants.”**

------------------------------------------------------------------------

## 12. Markov Blanket

For node X, its blanket contains:

``` text
parents
+
children
+
children's other parents
```

### 🧠 Memory Hack

X is freezing 🥶.

Its blanket wraps around only the closest family:

``` text
parents 👴
children 👶
co-parents 🤝
```

Once the blanket is known:

> the rest of the network gives no extra information about X.

------------------------------------------------------------------------

## 13. D-Separation

### 👶 Baby meaning

To say two nodes are conditionally independent:

> every path between them must be blocked.

### 🧠 Memory Hack

**D-Separation = شرطي طرق 🚧👮**

He checks **EVERY road**.

One road still open?

> NOT separated.

### GOLDEN RULE

``` text
Independence?
→ ALL paths must be blocked.
```

Never forget this.

------------------------------------------------------------------------

# 🛠️ D-SEPARATION READY CHECKLIST

For a statement like:

``` text
A independent of D given B?
```

do:

``` text
1. Draw/find every path A → ... → D.

2. On each path, identify:
   chain?
   fork?
   collider?

3. Apply conditioning.

4. If even ONE path stays open:
   NOT independent.

5. Only if ALL paths are blocked:
   independent.
```

------------------------------------------------------------------------

# 🧪 LECTURE EXAM — BN Representation

Use:

``` text
A → B
A → C
B → D
C → D
D → E
```

## Q1 — Joint factorisation

<details>
<summary>Answer</summary>

Ask each node for its parents:

``` text
A → P(A)
B → P(B|A)
C → P(C|A)
D → P(D|B,C)
E → P(E|D)
```

Multiply them.

</details>

## Q2 — Parameters

All nodes binary.

How many free parameters?

<details>
<summary>Answer</summary>

``` text
A: no parents → 1
B: 1 parent   → 2
C: 1 parent   → 2
D: 2 parents  → 4
E: 1 parent   → 2

Total = 11
```

</details>

## Q3

Is `B independent of C given A`?

<details>
<summary>Answer</summary>

Yes.

The fork:

``` text
B ← A → C
```

is blocked when A is observed.

The alternative path through D has a collider at D when it is not
observed.

</details>

## Q4

Is `A independent of D given B`?

<details>
<summary>Answer</summary>

No.

Conditioning on B blocks:

``` text
A → B → D
```

but this path remains open:

``` text
A → C → D
```

One open path is enough to destroy independence.

</details>

## Q5

What is the Markov blanket of D?

<details>
<summary>Answer</summary>

Parents:

``` text
B, C
```

Child:

``` text
E
```

No extra co-parent of E here.

So:

``` text
{B, C, E}
```

</details>

------------------------------------------------------------------------

# 🟢 MISSION 9 — WEEK 5: Bayesian Networks — Learning & Inference

## 🎯 The whole lecture

Week 5 Lecture 1:

> “How is the probability world represented?”

Lecture 2:

> “How do I answer probability questions using that network?”

------------------------------------------------------------------------

## 1. Learning CPT values

The graph structure is assumed known in this lecture.

For discrete CPTs, learning is commonly:

> MLE by counting.

MAP can also be used.

### 🧠 Memory Hack

CPT learning = supermarket stock count 🛒.

Count how often the child outcome happens under each parent situation.

------------------------------------------------------------------------

## 2. Diagnosis vs Prediction

### Diagnosis

You see the effect.

Ask for the cause.

``` text
Wet grass → did it rain?
```

### Prediction

You know the cause.

Ask for the effect.

``` text
Rain → will grass be wet?
```

### 🧠 Memory Hack

**Diagnosis = doctor 🩺**

Symptoms → cause.

**Prediction = weather app 🌧️**

Cause/conditions → future effect.

------------------------------------------------------------------------

## 3. Evidence, Query, Hidden

This is VERY important.

### Evidence

Known.

### Query

Wanted.

### Hidden / non-evidence

Not known and not directly wanted.

But you must still deal with it.

### 🧠 Memory Hack

A detective board 🕵️:

``` text
Evidence = clues pinned already 📌
Query    = the question mark ❓
Hidden   = suspects behind curtains 🥷
```

------------------------------------------------------------------------

## 4. Marginalisation returns

### 👶 Baby meaning

Hidden variable?

Do NOT delete it.

Run through all its possible states and add.

### 🧠 Memory Hack

**Hidden does not mean dead 💀.**

Hidden means:

> “Visit every room before leaving the hotel.”

------------------------------------------------------------------------

## 5. Exact Inference by Enumeration

### 🛠️ MASTER READY RECIPE

Every exact-inference question:

``` text
1. Mark EVIDENCE.
   These values are fixed.

2. Mark QUERY.
   This is what you want.

3. Everything else is HIDDEN.

4. List every possible hidden assignment.

5. For each full assignment:
   use the BN parent recipe
   to multiply the correct CPT numbers.

6. Add all valid hidden routes.

7. If the question is conditional:
   normalise/divide as required.
```

That is the core of the lecture.

------------------------------------------------------------------------

## 6. One hidden binary variable

Graph:

``` text
A → B → C
```

Question:

``` text
P(A=1, C=1)
```

A and C are fixed.

B is hidden.

So only two worlds matter:

``` text
A=1, B=0, C=1
A=1, B=1, C=1
```

Calculate both routes.

Add them.

### 🧠 Memory sentence

> **Fixed variables stay fixed. Hidden variables visit every state.**

------------------------------------------------------------------------

## 7. Two hidden binary variables

If S and R are both hidden:

``` text
S=0,R=0
S=0,R=1
S=1,R=0
S=1,R=1
```

Four routes.

### 🧠 Memory Hack

Two binary switches 🎛️🎛️ create four rooms.

Visit all four.

------------------------------------------------------------------------

## 8. Wet Grass style question

Graph:

``` text
       Cloudy
       /    \
Sprinkler  Rain
       \    /
      WetGrass
```

Question:

> probability grass is wet given Cloudy=1

Think:

``` text
Evidence = Cloudy=1
Query    = WetGrass=1
Hidden   = Sprinkler, Rain
```

Then:

``` text
4 hidden combinations
→ calculate each route from CPTs
→ add
→ normalise if needed
```

In the lecture's worked example, the final value is:

``` text
0.7452
```

The number matters less than the process.

------------------------------------------------------------------------

## 9. MAP inference

### 👶 Baby meaning

Given evidence:

> choose the most likely assignment for the query variable(s).

### 🚨 Do not confuse

Week 4 MAP:

``` text
choose most likely PARAMETER
```

Week 5 MAP inference:

``` text
choose most likely QUERY ASSIGNMENT
```

### 🧠 Memory Hack

Same word “MAP” 🗺️.

Different pin 📍.

Week 4 pin goes on a parameter.

Week 5 pin goes on a query state.

------------------------------------------------------------------------

## 10. Why enumeration gets expensive

More hidden variables → many combinations.

### 🧠 Memory Hack

Every hidden binary variable adds another light switch.

Rooms double, double, double… 🏨😵.

The lecture names faster advanced methods, but does not cover them.

------------------------------------------------------------------------

# 🚫 LOW-PRIORITY FOR THE 70% ROUTE

Know the names only; do not study derivations:

- Variable Elimination;
- Clustering;
- Sum-Product / Belief Propagation.

The lecture explicitly says these advanced exact methods are not
covered.

Also keep Decision Making as a light recognition concept, not a major
derivation target here.

------------------------------------------------------------------------

# 🧪 LECTURE EXAM — BN Inference

Graph:

``` text
A → B → C
```

All binary.

## Q1

Want:

``` text
P(A=1, C=1)
```

Which variable is hidden?

<details>
<summary>Answer</summary>

B.

</details>

## Q2

Which states must you consider?

<details>
<summary>Answer</summary>

``` text
A=1, B=0, C=1
A=1, B=1, C=1
```

</details>

## Q3

Why do you include both B values?

<details>
<summary>Answer</summary>

Because B was not observed and was not fixed by the query.

Both hidden states can contribute probability.

</details>

## Q4

What is diagnosis?

<details>
<summary>Answer</summary>

Reasoning from effect to cause.

Example:

``` text
Wet grass → probability it rained
```

</details>

## Q5

What is MAP inference?

<details>
<summary>Answer</summary>

Given evidence, choose the most probable assignment of the query
variable(s).

</details>

------------------------------------------------------------------------

# 🧠🔥 THE MASTER MEMORY PALACE — Weeks 1–5

Imagine walking through a ridiculous university.

## Room 1 — Probability Cafeteria 🥟

A giant **Sample Space samosa plate** contains every outcome.

A bouncer says:

> “Given B only!” 🚪

Bayes the shopkeeper changes his belief after seeing evidence.

------------------------------------------------------------------------

## Room 2 — MLE Mountain 🏔️

Parameters enter a beauty contest.

The data shout:

> “I LIKE this θ!”

MLE crowns the winner 👑.

A ball uses Gradient Descent to roll downhill.

A sigmoid slide turns scores into probabilities.

Naif 😂 assumes features stop talking after the class is known.

------------------------------------------------------------------------

## Room 3 — Entropy Bedroom 🧸

The room is chaos.

More uncertainty = more entropy.

A giraffe entering class gives huge self-information 🦒.

MI is two friends sharing a secret 🤫.

KL compares two lemonade recipes 🍋.

------------------------------------------------------------------------

## Room 4 — Decision Tree Forest 🌳

Every tree asks a question.

The best question removes the most mess.

A tree that memorises every training leaf gets overfitted and needs
pruning ✂️.

------------------------------------------------------------------------

## Room 5 — Confidence Security Gate 🛡️

Observed error arrives.

The guard adds a safety helmet.

More data → smaller helmet.

More confidence → bigger helmet.

Occam the barber ✂️ dislikes unnecessarily surprising classifiers.

------------------------------------------------------------------------

## Room 6 — Bayesian Coin Casino 🪙

Alpha eats heads.

Beta eats tails.

Posterior is a mountain.

MAP stands on the peak.

Posterior Mean balances the whole mountain.

Gaussian wears an L2 square shirt.

Laplace wears an L1 straight-line shirt.

------------------------------------------------------------------------

## Room 7 — Archery Range 🎯

Broken compass = Bias.

Scattered arrows = Variance.

MSE combines both problems.

------------------------------------------------------------------------

## Room 8 — Bayesian Network Family House 🏠

Every child introduces its parents.

X wraps itself in a Markov Blanket:

``` text
parents
children
co-parents
```

A road police officer checks **ALL paths** for D-Separation 🚧.

------------------------------------------------------------------------

## Room 9 — Hidden Variable Hotel 🏨

Hidden variables hide behind doors.

You must visit every possible room.

Multiply each route.

Add routes.

That is exact inference by enumeration.

------------------------------------------------------------------------

# ⚡ “IF YOU SEE THIS → DO THIS” MASTER TABLE

| You see in the question                     | Your brain does                                |
|---------------------------------------------|------------------------------------------------|
| “given that”                                | Conditional probability                        |
| effect observed, ask cause                  | Bayes / diagnosis                              |
| several separate routes to same event       | calculate each route + add                     |
| number of successes in fixed trials         | Binomial idea                                  |
| waiting until first success                 | Geometric                                      |
| “best parameter from observed data”         | MLE                                            |
| Logistic update                             | step opposite gradient                         |
| Naive Bayes classification                  | prior × feature probabilities, compare classes |
| unseen categorical value                    | smoothing                                      |
| surprise of one event                       | self-information                               |
| uncertainty of variable                     | entropy                                        |
| uncertainty left after clue                 | conditional entropy                            |
| how much X tells Y                          | MI                                             |
| best tree split                             | largest Information Gain                       |
| tree memorises training data                | overfitting → stop/prune                       |
| fresh independent test set + confidence     | Test Set Bound                                 |
| 99% confidence                              | δ = 0.01                                       |
| training-set bound + prior over classifiers | Occam                                          |
| Beta prior + Bernoulli data                 | add successes to α, failures to β              |
| data-only coin estimate                     | MLE = successes / trials                       |
| posterior peak                              | MAP                                            |
| posterior average                           | posterior mean                                 |
| Gaussian prior                              | L2                                             |
| Laplace prior                               | L1                                             |
| average estimate shifted                    | Bias                                           |
| estimates scattered                         | Variance                                       |
| total squared estimation error              | Bias² + Variance                               |
| BN joint                                    | one probability per node given parents         |
| binary node parameter count                 | double rows for each binary parent             |
| independence in BN                          | check ALL paths                                |
| chain/fork middle observed                  | path blocks                                    |
| collider unobserved                         | path blocked                                   |
| collider observed                           | path can open                                  |
| Markov blanket                              | parents + children + co-parents                |
| hidden variable                             | visit every state + add                        |
| effect → cause in BN                        | diagnosis                                      |
| cause → effect in BN                        | prediction                                     |
| most likely query state                     | MAP inference                                  |

------------------------------------------------------------------------

# 🚨 THE 20 TRAPS MOST WORTH REMEMBERING

- [ ] `P(A given B)` is not automatically `P(B given A)`.
- [ ] “Given” means shrink the world.
- [ ] PDF height is density; it may exceed 1.
- [ ] Hidden variable is summed out, not ignored.
- [ ] Likelihood fixes the observed data and varies the parameter.
- [ ] Logistic linear score is not itself a probability.
- [ ] Naive Bayes independence is **given the class**.
- [ ] One zero can kill a Naive Bayes class score.
- [ ] Rare event = high self-information.
- [ ] Entropy uses the whole distribution.
- [ ] KL is not symmetric.
- [ ] Independent variables have MI = 0.
- [ ] Largest Information Gain wins.
- [ ] Branch entropies must be weighted.
- [ ] 99% confidence means δ = 0.01.
- [ ] Simple Test Set Bound needs a fresh independent test set.
- [ ] MAP ≠ Posterior Mean.
- [ ] MSE uses Bias **squared**.
- [ ] D-separation requires **ALL paths blocked**.
- [ ] Collider behaves opposite to chain/fork when conditioning.

------------------------------------------------------------------------

# 🎮 FINAL 70% MISSION — Mixed Mock Exam

> Rule: Do it without notes.  
> Open answers only after committing to an answer.

------------------------------------------------------------------------

## Q1 — Conditional Probability

A question says:

> “Probability the student is a gamer **given** they study CS.”

What changes first?

<details>
<summary>Answer</summary>

Your world shrinks to CS students first.

Then measure how many of that smaller world are gamers.

</details>

------------------------------------------------------------------------

## Q2 — Bayes

A disease is rare.

A patient tests positive.

Why is the test accuracy alone not enough to know the probability they
actually have the disease?

<details>
<summary>Answer</summary>

Because Bayes also needs the prior/base rate of the disease and the
false-positive route.

A rare disease can still have a modest posterior probability after a
positive result.

</details>

------------------------------------------------------------------------

## Q3 — Random Variables

What is the difference between:

``` text
outcome HHT
```

and:

``` text
X = number of heads = 2
```

<details>
<summary>Answer</summary>

`HHT` is an outcome in the sample space.

The random variable X maps that outcome to the number `2`.

</details>

------------------------------------------------------------------------

## Q4 — MLE

12 successes from 20 Bernoulli trials.

MLE?

<details>
<summary>Answer</summary>

``` text
12 / 20 = 0.6
```

</details>

------------------------------------------------------------------------

## Q5 — Logistic Regression

What is the job of sigmoid?

<details>
<summary>Answer</summary>

Convert the linear/log-odds score into a probability between 0 and 1.

</details>

------------------------------------------------------------------------

## Q6 — Gradient Descent

Current weight:

``` text
4
```

Learning rate:

``` text
0.2
```

Gradient:

``` text
3
```

One update?

<details>
<summary>Answer</summary>

``` text
step = 0.2 × 3 = 0.6

new weight = 4 - 0.6 = 3.4
```

</details>

------------------------------------------------------------------------

## Q7 — Naive Bayes

Why is Naive Bayes “naive”?

<details>
<summary>Answer</summary>

It assumes features are conditionally independent given the class.

</details>

------------------------------------------------------------------------

## Q8 — Entropy

Which has higher uncertainty?

``` text
A: 50/50
B: 95/5
```

<details>
<summary>Answer</summary>

A.

50/50 is harder to predict.

</details>

------------------------------------------------------------------------

## Q9 — MI

Feature X is completely independent of target Y.

MI?

<details>
<summary>Answer</summary>

0.  

</details>

------------------------------------------------------------------------

## Q10 — Decision Tree

Two features have Information Gain:

``` text
A = 0.12
B = 0.43
```

Which should be preferred for the split?

<details>
<summary>Answer</summary>

B.

Largest Information Gain wins.

</details>

------------------------------------------------------------------------

## Q11 — Overfitting

A huge tree gets almost perfect training performance but poor new-data
performance.

Name the problem and one fix.

<details>
<summary>Answer</summary>

Overfitting.

Possible fix from the lecture:

- early stopping;
- post-pruning.

</details>

------------------------------------------------------------------------

## Q12 — Bounds

Confidence is 99%.

δ?

<details>
<summary>Answer</summary>

``` text
0.01
```

</details>

------------------------------------------------------------------------

## Q13 — Bounds intuition

Which normally gives a tighter simple test-set bound?

``` text
n = 100
or
n = 10,000
```

<details>
<summary>Answer</summary>

`n = 10,000`.

More independent test data reduces the uncertainty margin.

</details>

------------------------------------------------------------------------

## Q14 — Bayesian update

Prior:

``` text
Beta(2,3)
```

Data:

``` text
8 successes
2 failures
```

Posterior?

<details>
<summary>Answer</summary>

``` text
new α = 2 + 8 = 10
new β = 3 + 2 = 5

Beta(10,5)
```

</details>

------------------------------------------------------------------------

## Q15 — MLE / MAP / Mean

Which one means “posterior peak”?

<details>
<summary>Answer</summary>

MAP.

</details>

------------------------------------------------------------------------

## Q16 — Regularisation

Complete:

``` text
Gaussian → ?
Laplace  → ?
```

<details>
<summary>Answer</summary>

``` text
Gaussian → L2
Laplace  → L1
```

</details>

------------------------------------------------------------------------

## Q17 — Bias–Variance

Estimator:

``` text
Bias = 0.3
Variance = 0.02
```

MSE?

<details>
<summary>Answer</summary>

``` text
Bias² = 0.09

MSE = 0.09 + 0.02 = 0.11
```

</details>

------------------------------------------------------------------------

## Q18 — BN Joint

Graph:

``` text
A → B
A → C
```

What pieces do you multiply?

<details>
<summary>Answer</summary>

``` text
P(A)
P(B | A)
P(C | A)
```

Multiply the three pieces.

</details>

------------------------------------------------------------------------

## Q19 — D-Separation

Graph:

``` text
A → B → C
```

B is observed.

Is the chain path from A to C blocked?

<details>
<summary>Answer</summary>

Yes.

Observing the middle of a chain blocks that path.

</details>

------------------------------------------------------------------------

## Q20 — Exact Inference

Graph:

``` text
A → B → C
```

Question fixes:

``` text
A=1
C=1
```

B is unobserved.

How many B states do you consider?

<details>
<summary>Answer</summary>

Two:

``` text
B=0
B=1
```

Calculate both routes and add them.

</details>

------------------------------------------------------------------------

# 🏆 SCORE YOURSELF

``` text
18–20 correct
→ 🟢 Very strong on the high-yield core.

15–17 correct
→ 🟢 Good. Patch the missed concepts.

12–14 correct
→ 🟡 Core is forming. Repeat the recipes you missed.

Below 12
→ 🔴 Do not reread everything.
   Return only to the Missions you missed.
```

This score is a **revision diagnostic**, not a prediction of your
university mark.

------------------------------------------------------------------------

# ⚡ NIGHT-BEFORE EXAM: 25 THINGS ONLY

If time is dying, recall these from memory:

- [ ] Sample Space = all outcomes.
- [ ] Event = subset of outcomes.
- [ ] “Given” = conditional probability.
- [ ] Bayes = cause after seeing evidence.
- [ ] Independence = knowing one does not change the other.
- [ ] Marginalise = sum over unwanted discrete variable.
- [ ] Expectation = centre.
- [ ] Variance = spread.
- [ ] Likelihood = data fixed, parameter moves.
- [ ] MLE = parameter best fitting observed data.
- [ ] Gradient Descent = step downhill.
- [ ] Logistic = score → sigmoid → probability.
- [ ] Naive Bayes = conditional independence given class.
- [ ] Entropy = uncertainty.
- [ ] MI = information shared / uncertainty removed.
- [ ] Decision Tree chooses largest IG.
- [ ] Overfitting → early stop or prune.
- [ ] 99% confidence → δ 0.01.
- [ ] More test data → tighter bound.
- [ ] Beta update: α + successes, β + failures.
- [ ] MLE vs MAP vs Posterior Mean.
- [ ] Gaussian → L2; Laplace → L1.
- [ ] Bias = wrong centre; Variance = scatter.
- [ ] BN joint = each node given parents.
- [ ] D-separation: ALL paths blocked.
- [ ] Hidden variable: visit every state and add.

Yes, that is 26. The extra one is free 😂.

------------------------------------------------------------------------

# 🎓 “I HATE ACADEMIC LANGUAGE” TRANSLATOR

| Academic phrase         | Human translation                                   |
|-------------------------|-----------------------------------------------------|
| conditional probability | probability after I know something                  |
| marginal probability    | remove other variables by adding over them          |
| likelihood              | how well this parameter explains my data            |
| estimator               | rule that produces an estimate                      |
| entropy                 | uncertainty / mess                                  |
| conditional entropy     | mess left after a clue                              |
| mutual information      | how useful one variable is for knowing another      |
| impurity                | how mixed a tree node is                            |
| generalisation          | works on new unseen data                            |
| prior                   | belief before data                                  |
| posterior               | belief after data                                   |
| MAP                     | highest posterior point                             |
| bias                    | average aim is shifted                              |
| variance                | estimates jump around                               |
| DAG                     | directed graph with no directed cycle               |
| CPT                     | probability table for child under parent situations |
| d-separation            | graph test for conditional independence             |
| evidence                | known variables                                     |
| query                   | variable I want                                     |
| hidden variable         | not known/not wanted, but must be summed over       |
| inference               | answer a probability question using the model       |

------------------------------------------------------------------------

# 💚 Final Study Rule

Do not study a concept until you can recite its professor definition.

Study it until you can do this:

``` text
I see the question
↓
I recognise the idea
↓
I remember the weird picture
↓
I run the recipe
↓
I get the answer
```

That is the mission.
