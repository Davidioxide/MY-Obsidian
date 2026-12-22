# QuickQ:

### CS460: if multiple txn are waiting for the same item (A), if that item commits, then would the those txn get item A in the order of their tnx number? T1, T2, T3...

yes, in this course we specifically do that, but in industry it might be a different practice.

### CS460: in a multiversion management system, if WTS is assigned, then it is never going to be changed? 

yes, exactly


### CS460: If a txn decides to abort on its own, does it still send a "do not commit" to coordinator? 

yes
# CS237 [[CS237|CS237]]
## Imp

### The probability of drawing two cards and the first one is greater than the second one:

We shuffle a standard deck of cards. Each permutation is equally likely
Suppose we deal 2 cards
What is the probability that the second card is higher in rank than the first card?


*ans*
Lets first only consider the tie

Consider the sample space, which is $\binom{52}{2}$, meaning that the number of ways to choose two cards out of 52 cards.

Now lets consider the event space: $\binom{13}{1}$, meaning the number of ways we can pick one rank out of 13 ranks. that's for two cards. But notice that we have to choose the suits for them, for a single rank, for example, Ace, have four cards of different suits. Thus, we have to multiply it by $\binom{4}{2}$, representing the number of ways to choose suits for these two cards.

Together, the probability of getting a tie is $\frac{\binom{13}{1}\binom{4}{2}}{\binom{52}{2}} = \frac{1}{17}$
Now, the first card being greater than the second one is equally possible as the second one being greater than the first one, which is why they would share the rest of the possibilities: $(1-\frac{1}{17})/2 = \frac{8}{17}$, which is the probability that the second one is being greater than the first one, or vice versa.

### Why is it that $\mathbb{E}(\mathbb{E}(X)) = \mathbb{E}(X)$, but we can't do the same to $\mathbb{E}(\mathbb{E}(X \vert A))$  

We actually can, *sometimes*

We can do $\mathbb{E}(\mathbb{E}(X)) = \mathbb{E}(X)$ because $\mathbb{E}(X)$ is a constant, and the expectation of a constant is just the constant itself. But for $\mathbb{E}(\mathbb{E}(X \vert A))$ is a bit different

This is because it depends on what is A, and lets get the general formula first:

$$
\begin{gathered}
\mathbb{E}(\mathbb{E}(X \vert A)) = 
\begin{cases}
\mathbb{E}(X) & \text{if A is a random variable} \\
\mathbb{E}(X \vert A = A_{x}) & \text{if A = } A_{x} \text{, a fixed event that is not } \Omega \\
\end{cases}
\end{gathered}
$$

For example, $\mathbb{E}(X\vert Y)$, Y is a random variable, but in $\mathbb{E}(X\vert Y=y)$, is conditioned on the event that Y = y

We should be able to see that, if A is a collection of events that forms a partition of sample space, then expectation of it should simply take on value of X, since we can just apply the law of total expectation.

### The concept of $\Pr\left[ A \vert B \vert C \right]$, $\Pr\left[  A\vert B \cap C \right]$, and reason why $\Pr\left[  A \cap B | C \right] = \Pr\left[ A\vert B \cap C \right] \times \Pr\left[  B \vert C \right]$ 

First, the concept of $\Pr\left[ A \vert B \vert C \right]$ is not well-defined.
the conditional bar $\vert$ is a binary that takes two arguments, and it is not associative, not like $\cap \text{ or }\cup \text{and} \land \text{or } \lor$. Thus in reality, we normally use $\Pr\left[  A \vert B \cap C \right]$ to denote the situation when A is conditioned on both B and C. 

Now, the second one is chain rule:

$$
\begin{gathered}
\Pr\left[  A \vert B \cap C \right]\Pr\left[  B \vert C \right] = \left(\frac{\Pr\left[  A \cap B \cap C \right]}{\Pr\left[  B \cap C \right]}\right)\left(\frac{\Pr\left[  B \cap C \right]}{\Pr\left[  C \right]}\right) = \frac{\Pr\left[  A \cap B \cap C \right]}{\Pr\left[  C \right]}
\end{gathered}
$$
And, remember that 

$$
\begin{gathered}
\Pr\left[  A \cap B \vert C \right] = \frac{\Pr\left[  A \cap B \cap C \right]}{\Pr\left[  C \right]}
\end{gathered}
$$
Thus, we have proven that 

$$
\begin{gathered}
\Pr\left[  A \cap B \vert C \right] = \Pr\left[  A \vert B \cap C \right]\times \Pr\left[  B \vert C \right]
\end{gathered}
$$

### Understand the "Multiverse" aspect of probability and sample space 

we always want to perceive things from a different angle.
In Bayes' theorem, we see that:
$$
\begin{gathered}
\Pr\left[  A \vert B \right] = \frac{\Pr\left[ A \cap B \right]}{\Pr\left[  B \right]}
\end{gathered}
$$
, where, in geometric space, is essentially:
$$
\begin{gathered}
\Pr\left[  A \vert B \right] = \frac{\text{area}(A \cap B)}{\text{area}(B)}
\end{gathered}
$$
and we can understand this as change the sample space from omega to B. Hence the "world where B has happened", or more beautifully:

<div style='text-align:center; font-weight:bold; border: 2px white solid; padding:2%;'>
Conditioning on B replaces the entire sample space Ω with the smaller world B.
</div>

To make it easier, I claim that every event forms a new world, and any event happened later than the happened event, are but "events in A's world", or "events given A", if A were to happen. 


## Ext

### When is it most likely that the bomb explodes If a bomb has 0% probability to explode but the probability increase 1% every second ?

This is a classic question, but the function $h_n() = Pr[t = n]$ doesn't tell us when it is the most likely case that a bomb explodes. %%Note: $h_n()$ is called a *hazard function*, which means that the instantaneous probability that some event x happens given all previous events didn't happen. %%

Here is why:

the function $h_n() = Pr[t= n]$ tells us the probability that the bomb explodes at n-th second, *but it treats the explosion rather like an unconditional event*. However, in reality, for a bomb to explodes in this situation, it assumes: 

1. The bomb did NOT explode at time $t \in [0, n - 1],$
2. The bomb explodes at time $n$ 

Thus, the real probability that the bomb explodes at time n is actually:
$$
\begin{gathered}
f_{n}() = Pr[t= n] = h_{n} \prod\limits_{k=1}^{n-1} (1-h_{k})
\end{gathered}
$$, which is the real PMF for the conditional probability of bomb explosion.

If we treat this function to be continuous, however, it is much more complex, since k can take value from any real number $\in [1,n-1]$, and we ended up with formula:
$$
\begin{gathered}
f_{n}() = Pr[t= n] = h_{n} \prod\limits_{k=1}^{n-1} (1-h_{k})\\
\ln(f_{n}())= \ln \left(h_{n} \prod\limits_{k=1}^{n-1} (1-h_{k})\right)\\
\text{thus, we can do log(ln) transformation on this,}\\
f_n() = h_n \cdot\exp\left(\sum\limits_{k=1}^{n-1}\ln(1-h_{k})\right)
\end{gathered}
$$, notice that doing the log transformation makes it easier for us to differentiate the $f_n()$:
$$
\begin{gathered}
f_n^{\prime}() = 0
\end{gathered}
$$
such that after the differentiation, we can set the equation = 0 to find the local maximum, where it is the highest probability that bomb explodes. 

### Is there a correlation between the number of experiments (n) and maximum streak number?

Yes, it follows the following formula:
$$
\begin{gathered}
\text{Longest streak} \approx \frac{{\ln n}}{-\ln(1-p)}
\end{gathered}
$$
Proof: **await** [[Math Q#How to reason about correlation between the number of experiments (n) and maximum streak number? *cont* | Correlation between number of experiments and Max streak number]]
 

### How to understand independence geometrically?

Say two events A and B are independent, then arithmetically, it must be that

$$
\begin{gathered}
\Pr\left[ A \cap B \right] = \Pr\left[  A \right] \cdot \Pr\left[  B \right]
\end{gathered}
$$
Yet geometrically,

```TS
let Omega = area of sample space omega
let A = area of event A in sample space
let B = area of event B in sample space

let AB = area of event A intersection B in sample space
```

it must be that:

$$
\begin{gathered}
\frac{AB}{A} = \frac{A}{Omega}\\\\
\frac{AB}{B} = \frac{B}{Omega}
\end{gathered}
$$

Notice how we can interpret this:

It means that 

<div style='text-align:center; font-weight:bold; border: 2px white solid; padding:2%;'>
Zooming into the world of B does not distort the density of A
</div>

*common misconception*:
the claim above doesn't mean "Pr(A) in the world where B has happened = Pr(A) in the world where B has not happen", because they are fundamentally different, and this clause is false, as we can't generalize it in such a way, and it would be obvious if we turn it into formula: 
$$
\begin{gathered}
\Pr\left[  A | B \right] \not = \Pr\left[  A \vert B^c \right]
\end{gathered}
$$
%% 
lastly, 
%%

### HW 10 programming: the floating point issue and the default value stored in python if not typed `float` 

![[CS237HW10Q5.png]]

```python
import math
def answer(n: int, m: int, c: int, p: float) -> float:
# notice that we actually don't have to calculate the expected compensation of any situation where n <= m
# An represents the number of people who actually goes to the airport
	if n <= m:
		return 0
	elif p == 1:
		return (n-m) * c
	elif p == 0:
		return 0
		
	An = n
	expected_penalty = 0
	
	while An > m:
	p_ways = math.comb(n, An)
	p_go = math.pow(p, An)
	p_goNot = math.pow((1-p), (n-An))
	
	penalty = p_ways*p_go*p_goNot*c
	  
	expected_penalty += penalty
	An -= 1
	
	return expected_penalty
```

This version is logically correct, but numerically unstable. The expression

    penalty = math.comb(n, An) * math.pow(p, An) * math.pow(1-p, n-An) * c

forces early conversion to floating point via math.pow(), and multiplies very large
and very small numbers in an order that amplifies rounding error. Floating-point
multiplication is not associative, so the order of operations affects the result.

*Notice*: Math.pow() in python always return a floating point, even when the exact integer is possible. Thus it when we desire a more accurate form, we should use the `**` operator preserves integer, Fraction, or Decimal types when possible,
delaying float conversion and improving precision:

    penalty = math.comb(n, An) * (p ** An) * ((1 - p) ** (n - An)) * c

This reduces—but does not eliminate—the inherent numerical instability of computing
binomial probabilities directly.

*Reminder*: floating point arithmetics is not associative. 
`(a * b) * c    ≠    a * (b * c)`


### Why does binomial not approximate it well when the $p$ is too small? 

When $p$ is too small, the binomial distribution becomes extremely skewed and dominated by the zero‑count, so its shape stops matching the distribution you’re trying to approximate — unless you scale $n$ with it.

## Proof
### The linearity of Expectation

Take the definition of expectation first:

$$
\begin{gathered}
\mathbb{E}(X) = \sum\limits_{\omega \in \Omega}X(\omega)\Pr\left[ \omega \right]
\end{gathered}
$$
Then, we can try to plug in two random variables:

$$
\begin{gathered}
\mathbb{E}(X + Y) = \sum\limits_{\omega \in \Omega}\left(X(\omega) + Y(\omega)\right)\Pr\left[  \omega \right]\\

= \sum\limits_{\omega \in \Omega} X(\omega)\Pr\left[  \omega \right] + Y(\omega)\Pr\left[  \omega \right]\\
= \sum\limits_{\omega \in \Omega} X(\omega)\Pr\left[  \omega \right] + \sum\limits_{\omega \in \Omega}Y(\omega)\Pr\left[  \omega \right]\\

= \mathbb{E}(X) + \mathbb{E}(Y)
\end{gathered}
$$

### The Variance of continuous uniform random variable

$$
\begin{gathered}
\text{Var}(X) 
= \mathbb{E}(X^{2}) -\mathbb{E}(X)^{2}\\\\
\mathbb{E}(X)
= \int\limits_{-\infty}^{\infty}x \cdot f_{X}(x)\,dx = \frac{1}{b-a}\int\limits_{a}^{b}x \,dx = \frac{{a+b}}{2}\\
\mathbb{E}(X)^{2} 
= \left( \frac{{a+b}}{2} \right)^{2}\\
\mathbb{E}(X^{2}) 
= \int\limits_{-\infty}^{\infty}x^{2} \cdot f_{X}(x) \,dx
=\frac{1}{b-a}\int\limits_{a}^{b}x^{2}\,dx = \frac{1}{b-a} \frac{{x^{3}}}{3}\vert_{a}^{b} 
= \frac{1}{b-a} \frac{{b^{3}-a^{3}}}{3}=\frac{{b^{2}+ab +a^{2}}}{3}\\\\
\text{Thus,}\\
\text{Var}(X) 
= \frac{{b^{2}+ab +a^{2}}}{3}
-\left( \frac{{a+b}}{2} \right)^{2}
= \frac{(b-a)^{2}}{12}
\end{gathered}
$$
### The identity $\Pr\left[ A \cup  B \right] = 1 - \Pr\left[  \bar{A} \cap \bar{B} \right]$ 
we can start with De Morgan's rule:
$$
\begin{gathered}
(A \cup B)^{c} = A^{c} \cap B^{c}
\end{gathered}
$$
let us define $E$ in such a way:
$$
\begin{gathered}
E = A \cup B\\
\text{notice} \Pr\left[  E \right] = 1 - \Pr\left[  E ^{c} \right]\\
\text{hence }\Pr\left[  E^{c} \right] = \Pr\left[  (A \cup B)^{c} \right] = \Pr\left[  A^{c} \cap B^{c} \right]\\\\
\text{Thus,}\Pr\left[  (A \cup B)^{c} \right] = 1- \Pr\left[ A^{c} \cap B ^{c}   \right]
\end{gathered}
$$

## Quiz
### Quiz3 Q4

*Roll a fair three-side die, Let X = the outcome of the roll, what is the standard deviation of X?*

Know that we are trying to find out the standard deviation, we can plug in the formula:

$$
\begin{gathered}
\mathbb{E}(X) = \frac{{1+2+3}}{3} = 2\\
\end{gathered}
$$

$$
\begin{aligned}
\sigma = & \sqrt{\text{Var}(X)}\\
\\ = & \sqrt{\mathbb{E}(X^{2}) - \mathbb{E}(X)^{2}}\\
= &\sqrt{\mathbb{E}(X^{2}) - 4}\\
= &\sqrt{\sum\limits_{x \in \mathbb{R}_{X}}x^{2}\Pr\left[  X = x \right] - 4}\\
= &\sqrt{(1^{2}+ 2^{2}+3^{2})\times \frac{1}{3}  -4}\\
= &\sqrt{\frac{{1+4+9}}{3} - 4}\\
= &\sqrt{\frac{2}{3}}
\end{aligned}
$$


although it seems easy, we must realize that the step $\sqrt{\sum\limits_{x \in \mathbb{R}_{X}}x^{2}\Pr\left[  X = x \right] - 4}$ from previous formula is essentially LOTUS (Law of unconscious statisticians), which states that $\mathbb{E}[g(x)] = \sum\limits_{x \in \mathbb{R}} g(x) \cdot P[X = x]$. Now, it might be weird to use it, since in a lot of other questions, we normally see 

$$
\begin{gathered}
X = X_{1}+X_{2}+\dots X_{n}
\end{gathered}
$$

, and 

$$
\begin{aligned}
\mathbb{E}(X^{2})& = \mathbb{E}((X_{1}+X_{2}+...X_{n})^{2})\\
& = \mathbb{E}\left( \sum\limits_{i}\sum\limits_{j} X_{i}X_{j} \right)\\
& = \sum\limits_{i}\mathbb{E}(X_{i}^{2}) + 2\sum\limits_{i<j}\mathbb{E}(X_{i} X_{j})
\end{aligned}
$$
, but here, why don't we use it?

It all goes to the simple fact that we are finding the $\mathbb{E}(X^{2})$, where $X$ is a random variable of the outcome from a *single* roll. Because it is the outcome of a single roll instead of the sum of outcome of a set of rolls, we don't consider the cross terms $X_{i}X_{j}$ - we don't have two rolls. 

Since cross term is meaningless here, we should just apply the LOTUS to the expectation, and the result should be easy.

Remember, we only consider cross term if the random variable is the sum of a set of random variables.

## HW
### Homework 2 Q5:

![[CS237HW2Q5.png]]

*ans*

```python
def answer(r,b):
	print("Don't change the function name")
	l = len(min(r,b))
	det = 0
	tie = 0
	for i in range(l):
		if r[i] > b[i]:
		det = det + 1
		elif r[i] == b[i]:
		tie = tie + 1
	redWin = det/l
	blueWin = (l-det-tie)/l
	if redWin > blueWin:
		return "RED"
	elif blueWin > redWin:
		return "BLUE"
	else:
		return "EQUAL"
```


### Homework 3 Q5 How to construct a deck of cards cleanly:

![[CS237HW3Q5.png]]

implementing this problem is relatively easy, however, how can we improve our algorithm such that we don't have to hard code our deck?

*ans*

hardcode way: construct the deck of 

```Python
deck = ['A','2','3','4','5','6','7','8','9'.'10','J','Q','K'] * 4
```

then, we can shuffle the deck using  python library random.shuffle to shuffle the card and pop the last one, such that we can get the card and simulate the experiment of drawing with replacement. 

Also, another way allows us to simulate the experiment without pop() method from python, which is called "rejection". This is done by the following steps:
1. keep track of the cards (or, indices) being picked in an array or hash data structure
2. when that card (or index) is being drawn again, we reject it, and draw again
This can also ensure that the experiment is without replacement.

However, as we might see, both the solutions include some kind of hard-code, which is not what we want.

*AI response:*
```Python
def make_deck():
    deck = []
    for rank in range(2, 11):
        deck += [rank] * 4
    deck += [10] * 4 * 3      # J, Q, K
    deck += [11] * 4          # Aces
    return deck
```

```Python
RANK_VALUES = {
    "2": 2, "3": 3, "4": 4, "5": 5, "6": 6, "7": 7, "8": 8, "9": 9, "10": 10,
    "J": 10, "Q": 10, "K": 10,
    "A": 11
}
def make_deck():
    deck = []
    for rank, value in RANK_VALUES.items():
        deck.extend([value] * 4)
    return deck
```

### Homework 4 Q2d) 

![[CS237HW4Q2d.png]]

For this problem, we can do count by cases. 
There are four situations, generally speaking, for $D_n \in \{0,1,2,3\}$, meaning that for n 4-sided dice we roll, the probability that the maximum roll - minimum roll is in {0,1,2,3}

#### Case: when $D_n = 0$: 
in such case, it is obvious that we get all the rolls the same, thus the probability is $$(\frac{1}{4})^n \times 4$$, meaning that we get the same side n times, and since that there's 4 sides to choose for such cases, we multiply the probability by 4.

#### Case: when $D_n = 1$:

$$
\begin{gathered}
3\left[\left( \frac{2}{4} \right)^n - 2\left( \frac{1}{4} \right)^n\right]
\end{gathered}
$$

this formula works by first counting the ways to construct $D_n = 1$:
(min, max) = (1, 2) or (2, 3) or (3, 4)

and then, we calculate the possibility that all roll numbers are within the max and min (including max and min), which is 2/4 for a single roll, but there are cases where it doesn't construct a difference: where all numbers are min or all numbers are max, thus we subtract 2 times (1/4) ^ n. 

#### Case: when $D_n = 2$:

First, the ways to construct such difference are as following:
(min, max) = (1, 3) or (2, 4)
which gives us the probability 

$$
\begin{gathered}
2\left[\left( \frac{3}{4} \right)^n 
- 2\left( \frac{2}{4} \right)^n
+ \left( \frac{1}{4} \right)^n
\right]
\end{gathered}
$$

where, 2/4 indicates that we only capture two numbers in n rolls, and in case of (min, max) = (1,3) , it could be that we only captured (1, 2) or (2, 3), thus we subtract the probability of that. Notice that (1, 2) is no 3, and (2, 3) is no 1, thus according to the inclusion exclusion principle we should also plus it back, where it is no 1 and no 3, which is (1/4)^n
#### Case: when $D_n = 3$:

only one such case: (min, max) = (1,4)
thus it is 

$$
\begin{gathered}
1 - 2\left( \frac{3}{4} \right)^n +\left( \frac{2}{4} \right)^n
\end{gathered}
$$

Now that we have captured the PMF, we can construct CDF by sum them up.
#### Special note:

a wrong way to do the probability is the following:

for example, in case of $D_n = 1$, 
there are 3 ways to get difference of 1, which is (min, max) = (1, 2) or (2, 3) or (3, 4)
we count the probability by 

$$
\begin{gathered}
\left( \frac{2}{4} \right)^{n-2}\left( \frac{1}{4} \right)\left( \frac{1}{4} \right) \times 3
\end{gathered}
$$

since that we choose 1 max and 1 min and that the rest of numbers are either k or k+1 in the range. For instance, in the situation where min is 1 and max is 2, the rest of the numbers can be either 1 or 2.

Generally speaking, this method implements most of the logic, but it forgets the fact that the min and max chosen can have different positions, and in this formula we missed the term for permutations of locations of dedicated min and max.


### Homework 7 Q4 Diff btw the integration of $f(x)$ and $\mathbb{E}(ax+b) = a\mathbb{E}(x) + b$ 

the formula $\mathbb{E}(aX+b) = a\mathbb{E}(X)+b$ is under the assumption that x is a random variable. the integration of $f(x) = \int ax+b\,dx$, means that $ax+b$ is a function, and x is a variable but not necessarily random variable but just a variable for PDF/PMF. Thus, we can't apply the linearity of expectation right here.

### Homework 10 Q4 Reservoir sampling *cont*

![[CS237HW10Q4.png]]



## General
### It is easy to say that Pr(at least two cards are of the same rank) $\equiv$ Complement(no cards are of the same rank at all). But what about the Pr(at least three cards are of the same rank) ?

The probability of at least two can follow the same strategy of calculation at least one. In particular, we used complement of none to calculate at least one, so that it is equal to 1 - Pr(0), and that we can reason for the same that at least two is just $1 - Pr(0 \cup 1)$, but that since we think getting exactly 1 and getting exactly 0 are mutually disjoint, $Pr(0 \cup 1) = Pr(0) + Pr(1) - Pr(0 \cap 1) = Pr(0) + Pr(1)$, thus, the probability of at least two = $1 - Pr(0) - Pr(1)$. 
### Suppose we have a deck of cards, and we draw 13 from them. What is the probability that the last one is an Ace?

It is equivalent to $\frac{{51 \choose 3} * {4 \choose 1}}{52 \choose 4}$
That means in all possible ways of drawing four cards, what are the ways to draw 53 cards, and make the last card one of the four Aces.
### How to solve the probability in structure of `if(){}else(){}`

```python
if (){
	Do A()
}else if(){
	Do B()
}else {
	Do C()
}
```

say that if has Pr(a), else if() has Pr(b), and that else has Pr(c), how to calculate them?

Note that those events are actually the partition of the whole sample space.
Lets say that if(A), else if(B), else

then the probability in the first if block happening is $Pr(A)$,
then the probability in the second else if block happening is $Pr(\lnot A \land B)$
then the probability in the else block happening is $Pr(\lnot A \land \lnot B)$
### Probability of not A and probability of not B are given, but the probability of not a or not b is not the sum of those two, why?

It is like even we are given $Pr(A) \text{ and } Pr(B)$, we can't compute $Pr(A \cup B)$ until we know that they are disjoint, because the inclusion-exclusion principle states that $Pr(A \cup B) = Pr(A) + Pr(B) - Pr(A \cap B)$, where, we don't know $Pr(A \cap B)$

Similarly, we don't know if $Pr(\lnot A)\text{ and } Pr(\lnot B)$ are disjoint (well, they are most likely not), so that we can't just add them up.

### For the random variable X = “Count the number of flips until the coin shows heads” What is $\Pr\left[ X > k  \right]$ for $k > 0$ ?

The probability of each flip getting a tail is $\frac{1}{2}$, and thus $Pr(X > k) = (\frac{1}{2})^k$, because we have to get $k$ tails before the head appears.
### Could the CDF of $\Pr\left[  X < k \right] = \Pr\left[ X \leq k \right]$ ?

Yes, but if and only if Pr(X=K) = 0,
which usually happens in the setting of continuous probability

### Why do we say that PDF is not a probability function: The essence of PDF

Because PDF doesn't give us the probability, rather, it gives us the *rate of change* of probability at a given point. There're some reasons that we have it:

1. In a situation where probability is continuous, we can get the probability of a certain range, but sometimes we also want one more thing: the rate of change of probability. Merely CDF doesn't give us that, so we have to get its derivative: PDF, to see those two things. Now, let's understand this with an example: Now we are animals and we can smell that it is definitely going to rain in next 24 hours, so $Pr(X \leq 24) = 1$, but that is way too bad for us if we are going to wait in our cave all this time, in fact, imagine two distributions: the first one is uniformly likely to rain in next 24 hours, which is bad, and the second one is that for the first 12 hours, it is almost impossible to rain, and that for the second 12 hours, the probability of raining increase drastically. You see, although $Pr(X \leq 24) = 1$ is true for both cases, they have very different behavior. The second distribution is actually more common in real life, and it can benefit us to know the rate of change, because then we know the overall behavior of weather and can thus respond better to it - we can go out and collect food in first 12 hours where it is not likely to rain and rest in our cave in the second 12 hours. Also, imagine your kid is out there in the 12th hour after you know it is going to rain, and you know that probability of raining starts to skyrocket at this time, you will call your kid to come back, right? 

2. The second one is a mathematically fact: we can assign probability to a single point in PMF, but doing so in a setting where probability is continuous could very much be meaningless, since each point's probability evaluates to 0. Still, we want to know the rate of change of probability, not only the sum of them in a range, right? So PDF is a way to assign the distribution to a range, which tells us all about the rate of change of probability at each point and the overall behavior of the probability.

### The differences between PMF,PDF,CDF

PMF assigns probability to discrete points 
PDF assigns the rate of change of probability (distribution, or trend) to a region
CDF assigns the sum of probability of a given range (for both discrete and continuous)

%% 
Notice that :
PMF is meaningless in continuous probability
PDF doesn't exist for discrete probability
CDF exist and has meaning in both discrete and continuous setting.
%%
### Can we construct PDF first for problem $Y = X^2$, when X is uniform in the range \[-1,1\]. It seems that for this problem we always construct CDF first, but then, i can't think of  a way to construct PDF first and get the CDF of $\sqrt{y}$

It is hard to come up with a PDF first, and that operations like $x^2$ is non-linear, and would twist the graph such that it is hard to construct PDF (rate of change of probability) of some event. Thus, it might be easier to construct CDF first.

### How does the $P(A \cap B)$ evaluate to $P(A)$ (sometimes)?

This is likely one of the following situations:
1. $A = \{A\}, B = \{A\cap X\}$, then $A\cap B = A$ 
2. $A \subseteq B$, if $A$ is a subset of $B$, then evaluating $A\cap B$ is equivalent to evaluating $A$
### Does a random variable map the outcomes of a sample space into real number, or map events of a sample space into real number?

It must always map the outcomes into real number

for example:
$X(\omega)$ = number of balls selected in outcome $\omega$

and there might be multiple events that result in outcome $\omega$
### why is cancer problem probability low

The cancer test probability is low because most of people don't have cancer, but their test contribute to the false positive so much that it overweights the true positives, resulting in overall low chance of Pr(cancer| positive)

Mathematically speaking, $$Pr(\text{cancer \vert  positive}) = \frac{Pr(\text{positive \vert  cancer}) \times Pr(\text{cancer})}{Pr(\text{positive})}$$
by Bayes' theorem.
Now, Pr (positive | cancer) is high because the test is accurate, but Pr(cancer) is low because most people don't have cancer. On the other hand, Pr(positive) = Pr(positive | cancer) + Pr(positive | not cancer), by law of total probability thus, the total probability is low.

This is not reflecting real life because this is describing the probability that a randomly chosen person having cancer given test positive. But in real life, we normally only take the test if we have symptoms. 

### Understanding that 3 heads out of five flips is ${5 \choose 3} \times (\frac{1}{2})^5$ 

Firstly, getting head is 1/2 probability and getting tail is 1/2 probability,
thus getting 3 heads and 2 tails is $\left( \frac{1}{2} \right)^3 \times \left( \frac{1}{2} \right)^2 = \left( \frac{1}{2} \right)^5$

But then, assuming that the tails are just there in a row, and we have to insert the heads into them to construct different arrangements. Thus, we have ${5 \choose 3}$ ways to do it.

Together, this event is of probability $\left( \frac{1}{2} \right)^5{5 \choose 3}$

### Relation btw disjoint and independent

This is an important question, and we can break it into two parts:

1. If A and B are disjoint, are they independent?
2. If A and B are independent, are they disjoint?

#### To answer the first question:
$$
\begin{gathered}
A \cap B = \emptyset \to Pr(A \cap B) = 0
\end{gathered}
$$, however, remember that for two events to be independent, we need:
$$
\begin{gathered}
Pr(A \cap B ) = Pr(A) Pr(B)
\end{gathered}
$$, but since we know that $Pr(A \cap B) = 0$ already, then it must be $Pr(A) = Pr(B) = 0$ that they are independent, but if that condition is not met, than they are disjoint but not independent.

#### To answer the second question, we have 
$$
\begin{gathered}
Pr(A \cap B) = Pr(A) Pr(B)
\end{gathered}
$$, as we see, if they are disjoint, it must be that $Pr(A \cap B) = 0$, thus if $Pr(A) \geq 0 \cap Pr(B) \geq 0$, they are not disjoint, because then it would be $Pr(A \cap B ) \geq{0}$

#### Conclusion

Thus, as we see above, disjointness and independence doesn't imply each other, it is more like that they themselves are "independent".

#### Example1:

Imagine tossing a coin
events: {head, tail}

```TypeScript
let A = getting a head
let B = getting a tail
```

and:
$$
\begin{gathered}
Pr(A) = \frac{1}{2}\\
Pr(B) = \frac{1}{2}\\
Pr(A \cap B) = 0
\end{gathered}
$$, and $Pr(A \cap B) = 0$ implies the fact that they are disjoint,
however, 
$$
\begin{gathered}
Pr(A \cap B) \not = Pr(A)Pr(B)
\end{gathered}
$$, thus they are not independent.

Thus, this is an example where two events are disjoint but not independent.

#### Example2:

Imagine taking tests on both CS237 and CS330, and those two events are independent.

```TypeScript
let A = getting 100% on CS237
let B = getting 100% on CS330
```

and given:
$$
\begin{gathered}
Pr(A) = \frac{1}{2}\\
Pr(B) = \frac{1}{2}
\end{gathered}
$$, thus, we have $$
\begin{gathered}
Pr(A \cap B) = Pr(A)Pr(B) = \frac{1}{4}
\end{gathered}
$$, and we see that they are independent but not disjoint, because $Pr(A \cap B) = 0$.

Thus, this is an example of being independent but not disjoint.

#### Example3:

#### Now, to make two events disjoint and independent, we must follow the following rule:

1. $Pr(A \cap B) = 0$
2. $Pr(A \cap B) = Pr(A)Pr(B)$

Combine them, and we get:
$$
\begin{gathered}
Pr(A \cap B) = Pr(A)Pr(B) = 0
\end{gathered}
$$, which, is only possible when $Pr(A) = 0 \lor Pr(B) = 0$

#### Now, lets try to construct such a case.

Imagine drawing a number from real numbers $\mathbb{R}$

```TypeScript 
let A = drawing 1
let B = drawing 2
```

It is obvious that they are independent.
and we have:
$$
\begin{gathered}
Pr(A) = 0\\
Pr(B) = 0\\
\text{and}\\
Pr(A \cap B) = Pr(A)Pr(B) = 0
\end{gathered}
$$, and they are disjoint because $Pr(A \cap B) = 0$

Thus, this is an example that they are both independent and disjoint (I mean, after all, drawing a single number and get both 1 and 2 are indeed 0, and indeed impossible to happen at the same time, resulting in disjointness)

#### However, lets play with this example for a bit:

Instead of drawing only one number, we draw two in this experiment.
We still assume independence.
And we have:

$$
\begin{gathered}
Pr(A) = 0\\
Pr(B) = 0\\
Pr(A \cap B) = 0 \text{, since they are independent}
\end{gathered}
$$

, notice that $Pr(A \cap B) = 0$ implies that two events are disjoint, but logically, drawing two numbers and get the results {1, 2} is completely possible. Thus, this is a probabilistic disjointness but not logical disjointness because logically they can still happen at the same time and are not disjoint, but measured in probability they are disjoint.

### When to use $1/5$ and when to use $5/6$ in a die-rolling experiment?

We really have to be clear that in a six-faced fair die, 6 is the sample space, and we use 1 and 5 differently. 1 means only one event is allowed and 5 means five events are allowed. 

Note, even if we are only rolling it once, but in this roll 5 events are allowed, say "we dont want the number to be 1", then it means we can get {2,3,4,5,6}, thus we use 5/6

On the other hand, if only 1 event is allowed, we then use 1/6. For example "we want only 1". In such case, the allowed event space is only the roll {1}. Thus, we use 1/6.

Therefore, it is not about how many times we roll them, but about the allowed event space.

### Let x be the number of toss until getting a head, what is the expected value of x? 

According to the law of linearity of expectation:
$$
\begin{gathered}
\mathbb{E}(X) = \sum\limits_{i=1}^{n}x_i\\
= \sum\limits_{k=1}^{\infty} k \left( \frac{1}{2} \right)^k
\end{gathered}
$$

, if we assume that x is an indicator random variable. 

and, if we use the formula of sum of geometric sequence:

$$
\begin{gathered}
\sum\limits_{k=1}^{\infty} k \left( \frac{1}{2} \right)^k = 2
\end{gathered}
$$

, now this formula is something that we need to calculate more.
Before we dive in, we should generalize the probability of a single roll as $r$, and that it should be true that $\vert r \vert < 1$
$$
\begin{gathered}
\sum\limits_{k=1}^{\infty}k\left( r \right)^k = \,?\\
\text{as we can see, this is a hard one, but we can utilize derivatives:}\\\\
\text{first,}\sum\limits_{k=1}^{\infty}r^k = \frac{r}{1-r},\text{thus}:\\
\frac{d}{dr}\left[\sum\limits_{k=1}^{\infty}r^k\right] = \frac{d}{dr}\left[\frac{r}{1-r}\right], \text{thus:}\\
\sum\limits_{k=1}^{\infty}k\,r^{k-1} = \frac{1}{(1-r)^2}, \text{thus:}\\
\sum\limits_{k=1}^{\infty}k\, r^{k} = \frac{r}{(1-r)^2}
\end{gathered}
$$

, and that if we substitute the value of r:

$$
\begin{gathered}
\sum\limits_{k=1}^{\infty}k\, \left( \frac{1}{2} \right)^{k} = \frac{\left( \frac{1}{2} \right)}{\left( 1-\frac{1}{2} \right)^2} = 2
\end{gathered}
$$

, but, of course we might just use some algebraic trick on this instead of doing differentiation here. : )
### Why is the probability of getting word "proof" given random typeing $\left( \frac{1}{26} \right)^{5}$ instead of  $2\left( \frac{1}{26} \right)^{5}$

"Proof" has 5 letters, and in each position, only one correct letter is allowed.

<div style="text-align:center; font-weight:bold">
p r o o f
</div>

, and I can see that I was thinking about "oh, but you stupid, there's two o's".
Yes, but each position only tolerate one correct o. and choosing o from all letters is 1/26

you see, if only we had o1 and o2, then the spelling 
1. p r o1 o2 f
2. p r o2 o1 f

can be both correct, but we don't have two o's.

### n people throw their hats at random and what is the expected number of people who get their hat back? 

According the to law of linearity of expectation:

$$
\begin{gathered}
\mathbb{E}(X) = \left[\sum\limits_{i=1}^{n} \mathbb{E}(X_i)\right]\\
= n \cdot \frac{1}{n}\\
=1
\end{gathered}
$$

### Why is that $\mathbb{E}(2X\,\mathbb{E}(X)) = 2\mathbb{E}(X)\mathbb{E}(X)$?

This is because $\mathbb{E}(X)$ is a constant, and thus by the linearity of explanation, it should be that $\mathbb{E}(cX) = c\mathbb{E}(X)$, thus we can convert the formula above:
$$
\begin{gathered}
\mathbb{E}(2X\mathbb{E}(X)) = \mathbb{E}(X)\mathbb{E}(2X)= 2\mathbb{E}(X)\mathbb{E}(X), \\
\text{ again, according to linearity of expectation}\\
\text{if we want to simplify it further, we can turn it into } 2 (\mathbb{E}(X)^2)
\end{gathered}
$$

### Independent trials and dependent probability
To correct myself, the probability of a single trial is not "dependent" on previous trials, a single trial is memoryless Bernoulli, yet the probability of "get the first success in k" is dependent and has memory. 

More formally, the probability of a single trial is $p$,
the probability of "get the first success in k", however, is
$$
\begin{gathered}
(1-p)^{k-1}p^{1}
\end{gathered}
$$
it depends on previous trials, since if you have a success already, you won't continue doing it anymore.

Also consult with the [[SYNC/BU/BU-4Se-26S/Q#When is it most likely that the bomb explodes If a bomb has 0% probability to explode but the probability increase 1% every second ?|the bomb question]], as the probability of a single event is similar to the hazard function

#### Example
- let $A_{\alpha}$ = the event that we get a head within $\alpha$ tosses.
- let $A$ = the event that we eventually get a head, hence $\Pr\left[  A \right] = \Pr\left[  \lim\limits_{\alpha \to \infty} A_{\alpha} \right]$.
- let $B$ = the event that we get a head in next toss. 

Notice that 
$$
\begin{gathered}
\Pr\left[  A_{\alpha} \right] = 1 - \left( \frac{1}{2} \right)^{\alpha}\\
\Pr\left[  A \right] = 1\\
\Pr\left[  B \right] = 0.5
\end{gathered}
$$

But does it mean that if we are at $k - 1$ toss for $k \in \mathbb{N}$, the next toss is definitely going to be a head?

No, the next one still has probability of $0.5$, because it is memoryless.

One other important reason here is that a probability of 1 doesn't guarantee the success. 
A probability‑1 event means it happens _almost surely_ in the infinite limit, not that it must occur at any particular finite time.
### When do we need pairwise independence and when mutual independence

We need *pairwise independence* when your proof only cares about *pairs* of random variables (second‑order structure: covariances, variances, pairwise intersections).

We need *mutual independence* when your proof cares about *three or more variables at once* (higher‑order structure: joint intersections, products of 3+ variables, Chernoff bounds, LLN).

### If $A = \{A1,A2,A...A_{n}\}$, and each $A_{x}$ follows a geometric distribution, then does A follow any distribution?

If $A = \sum\limits_{i=1} A_{i}$, and each $A_{i}$ is independent from each other, then A is a negative binomial distribution. 

If $A = \prod\limits_{i=1} A_{i}$, and each $A_{i}$ is independent from each other, then A does have a distribution, yet it can't be named by any 1D distributions.

otherwise, A as a collection or set, we can't describe the distribution of A using a single 1D named distribution.

### Why is it that $\Pr\left[  X \geq a \right] \leq \Pr\left[  X^{2} \geq a^{2} \right]$ or $\Pr\left[  X\geq a \right] = \Pr\left[  X -c\geq a-c \right]$? for $a > 0$  and random variable $X \geq 0$

$\Pr\left[  X \geq a \right] = \Pr\left[  X-c \geq a-c \right]$, this is simply the linearity in inequalities. 

At anytime when we have $X \geq 0 \cap a>0$, it must be true that 
$\Pr\left[  X\geq a \right] = \Pr\left[  X^{3}\geq a^{3} \right]$

But notice that $\Pr\left[ X \geq a \right] = \Pr\left[  X^{2} \geq a^{2} \right]$, which is because in this case, $X<-a$ is also included. 

### What is the interpretation of PMF approaching PDF, when the number of trials approaches infinity? (binomial -> normal) 

As the n approaches $\infty$, the PMF shrinks its probabilities like $\frac{1}{n}$, and the curve become smoother, such that it still keeps the shape but smoother.

more formally:

- As $n$ grows, each individual probability $\Pr\left[ X=k \right]⁡$ gets smaller.
- Yet the overall shape of the distribution still looks like a bell curve.


### In continuous geometric, we name that $\delta$ is a small time interval, and use it in the probability, but what if the event is not time related? 

Time is but a simple unit that we can use, but $\delta$ can be of any unit, like 3bugs / file, 1 bug / block of code, as long as it's "events per unit".
### How to define big $n$ and small $p$ in Poisson distribution? 

Big n and small p is but an abstraction, in fact, we use poisson distribution when we see a rate, but can't get the exact probability. 

### Why is it that $1- \Phi(-x) = \Phi(x)$ ? 

Because the distribution is symmetric, we have 
$$
\begin{gathered}
\Phi(-x) = 1- \Phi(x)
\end{gathered}
$$
Thus, we have 
$$
\begin{gathered}
\Phi(x) = 1 - \Phi(-x)
\end{gathered}
$$
### Reasoning about $\Pr\left[  x_{1}\leq y \leq x_{2} \right] = \Pr\left[  y\leq x_{2} \right]-\Pr\left[  y\leq x_{1} \right]$ 

This is a bigger CDF A subtracting a smaller CDF B who probability is already included in A, thus we need to exclude B from A, thus the subtracting part.

# CS330 [[CS330|CS330]]

## Lab
### Lab 12/2/20 Q4

Now, since we are given that one edge changed, then there must be u and v at each end of the edge. If any distance is affected, we see that distance to v or distance to u must be affected, thus, by only checking if dist\[u\] and dist\[v\] are the same as before, we can ensure that nothing needs to be changed. However, if they happen to be changed, we know that every child of u or v must be changed if dist\[u\] or dist\[v\] changed.
## HW
### HW11: Why is it that we have to store the parent value to find out the best gift 

![[CS330HW11Q1.png]]


```Text
Algorithm: computeOpt(G)

M = {}
Best = {}

for v in G from leaves up to root:
    for g in {0,1,2}:
        sum = 0
        for c in v.children:
            m = +∞
            for g' in {0,1,2}:
                if g' != g and m > M[(c,g')] + fired(g,g'):
                    m = M[(c,g')] + fired(g,g')
                    Best[(v,g,c)] = g'
            sum += m
        M[(v,g)] = sum

return M, Best
```

*Why we store the parent’s value*:  
A node’s optimal choice is *conditional* on what its parent chooses.  
This means each node does NOT have a single best value — it has one best value for each possible parent value. Therefore, the DP table must store results indexed by `(node, parent_value)`.

In the algorithm, the parent tries all possible values `g ∈ {0,1,2}`. If we only stored a single “best value” for each node, that value would be overwritten each time the parent tries a new `g`. The final stored value would only correspond to the last parent value tried (here, `g = 2`), which is only a *local* optimum, not the global one.

To obtain the true global optimum, we must keep all DP results:

- `M[(v,0)]` = best value of subtree rooted at `v` if parent takes value 0  
- `M[(v,1)]` = best value if parent takes value 1  
- `M[(v,2)]` = best value if parent takes value 2  

Only after computing all three can we choose the globally optimal assignment.

The `Best[(v,g,c)]` table stores, for each parent value `g`, which value `g'` the child `c` should take. This allows us to reconstruct the optimal choices top‑down once we pick the best root


## General
### How to understand that the G-S algorithm can just go one step further to make a better matching
 
According to the *Algorithm Design*, G-S algorithm should return a single stable matching for the same input (A,B, Proposing side (which is A or B)), so that it shouldn't really be a better solution for the same input, it is always the BEST solution for this proposing side. 

### Why is it that we can replace $O(nD)$ with $O(n+m)$, but that for $nD^3$ we can't do $nm^3$? 
 
n = number of vertices
m = number of edges
D = average degree

we should replace nD with n + m, where m is the number of all the edges. This makes sense because $nD \leq 2m$, since for each edge in BFS we can process them two times (once from each vertices at each end). Thus, we can bound the totally runtime of it into $O(m)$, but since that we are also touching every node (vertices) one time, we say it is $O(n+m)$

see a more detailed explanation in [[CS330#The big Oh of going through each edge of nodes in a BFS]]

But the same trick doesn't work for $nD^3$ because $n+m$ is a bound for $nD$, not just for D, so for $nD^3$, if we are using the same method, then it should evaluate to $(n+m)D^2$

### Are there functions that are not related asymptotically?
 
yes, a particular example is 
$f(n) = n$
$g(n) = n^2 \sin^2 n$
where, g(n) vibrates around f(n) and doesn't become an upper bound nor a lower bound.
### How does the definition of topological order explain the fact that if $v_1 \text{ and } v_2$ are disconnected, then the order can be either $v_1 \text{ or } v_2$ ?

The definition doesn't limit that there's only one unique ordering. In particular, if there's no connection between $v_1$ and $v_2$, then the rule that one must appear before another doesn't apply because there's no "before or after" relationship between them. Thus $v_1,v_2$ and $v_2,v_1$ are both valid orderings.

### The difference between a heap and a binary search tree:

Binary Search Tree (BST): Optimized for fast _search_, _insert_, and _delete_ by key.
Heap: Optimized for fast access to the _minimum_ or _maximum_ element.

the main difference is their rules: 
for binary trees, left child $<$ than parent, right child $\geq$ parent
for heap trees, min heap tree: child $\geq$ parent, max heap tree: child $<$ parent 

### If $f(n) = \Omega(g(n))$, then does it mean that $g(n) = O(f(n))$?

Yes, because f(n) is a lower bound of g(n), g(n) must be an upper bound of f(n)

### What is the essence of those big Oh, Theta, and Omega expression if stand alone?

we know that f(n) = O(g(n)) means that g(n) is an upper bound of f(n), but when standing alone, what does it mean to do O(w(n))?

This is one of those questions we would really benefit knowing, and their essence is actually making our understanding way more clear:

O(g(n)) = {f(n) | f(n) grow no faster than g(n)}
$\Omega$(g(n)) = {f(n) | f(n) grow no slower than g(n)}
$\Theta$(g(n)) = {f(n) | f(n) grow at the same rate as g(n)}

so each of them is a set of functions that meet the requirement. 
Now, lets review the term f(n) = O(g(n)), it actually means "f(n) belongs to the set of functions that grows no faster than g(n)", whose meaning is more precise using the term
$$
f(n) \in O(g(n))
$$

  

### Internal connectivity of a cut: does it have to be connected in the same cut? 

No, it doesn't have to be it that way.

### Can cut property work in more than two properties?

Not automatically. 

when we quote on the cut property, we assume that this cut forms two clusters that form  a partition of the whole set, and that the lightest edge connecting two clusters must be within the minimal spanning tree. 

#### Example1:

Now imagine, that we are assuming that a cut forms three clusters that forms a partition of the whole set. They are A, B, and C.

Now imagine, we don't actually need to connect {A, B}, {B, C}, {C, A} at the same time, because that can form a cycle. In fact, when we can get from A to B to C directly, we don't even need any edges from A to C directly, as it might increase total weight by introducing unnecessary edges. 

### What is the difference between Kruskal's and Prim's algorithm for MST?

Kruskal's method finds the global min edge while Prim's finds the local min edge. Thus, in each step, Prim must be a tree, and Kruskal doesn't even have to be interconnected.

For more about the procedure of MST algorithms, consult with [[CS330#MST algorithms|MST algorithms]]

### Why is it in finding the augmenting path, we don't care about the directions of the edges? We manually created those backward edges in residual graph, and they don't exist in the real graph, then why can we ignore the directions and push more in those backward edges? 

It is not adding flow to the reverse direction, but to cancel the assigned flow. For example, if we assign 10/15 to an edge $(u,v)$, then in the residual graph, $(u,v)$ has value 5, because we can assign 5 more units of flow, and the backward edge $(v,u)$ has 10, since we can cancel at most 10 units of flow. 

### Why limit the graph input value to integers for some network flow algorithms? 

Ford–Fulkerson’s runtime analysis depends on the fact that each augmentation increases the flow by at least 1 unit. If capacities are non‑integers, that guarantee disappears, so you need a different algorithm that enforces a minimum augmentation size.

For example, we can have flow values of x.5, but then we need to set the minimal augmentation size into 0.5 or 0.1, such that we can guarantee that each augmentation is going to augment the flow value by at least 0.5 or 0.1. 

### what it means to be undecidable, and how to find something is undecidable

A decision problem is undecidable if: No algorithm can correctly decide every input and always halt.

Equivalently:
- There is no Turing machine that halts on all inputs and gives the right yes/no answer.
- No matter how clever you are, no finite mechanical procedure can solve it for all cases.
# CS391 [[CS391|CS391]]

## General
### what is ternary?
 
It is a compact way to write the conditional logics.

```JavaScript
condition ? valueIfTrue : valueIfFalse
```

equivalent to 

```JavaScript
let x;
if (condition){
	x = valueTrue
}else{
	x = valueFalse
}
```

### What is ```Promise<void> ```

```Typescript
Promise<void>
```

This is a keyword that tells the error checker and TS compiler that this function will resolve (finish), but it will not return a value. This is a way to communicate with compilers and error checkers. And to a large extend, we write this to prevent unwanted error checks on this function.
### keyword `default` in TS

It marks the primary export of a module.

### Value of if statement and values other than True

The if statement will also treat any value as True except for the following:
1. False
2. 0
3. -0
4. ""
5. null
6. undefined
7. NaN

### What is `useState()`

```TypeScript
const [count,setCount] = useState(0);
```

the code above set up a variable (not a normal one, but a react state), and registers it with react, and provide a setter function (, or, we can think of it like a link to change the state we've declared), and use it like this

```TypeScript
setCount((prevCount)=>{
	prevCount ++;
})
```

we can't change this function, but we can pass in a function to tell how react should update the variable, in this case, the arrow function that we passed in defines how react should update the value. It doesn't have to be a function - it can also be a direct re-assignment:

```TypeScript
setCount(1);
```

But now, instead of using it as is, we should understand why not just use a normal variable, but a *react state* : if we use a normal variable in the component, it is like setting a "private" in java, where it means the variable is not visible to client: in react, using a normal variable in components means we are not letting react taking control over it, and thus react doesn't re-render if the variable changes. Instead, if we use a react state, then react fully knows this variable and takes control to update it - when the state changes, react will figure out the way to re-render.

Alternatively, think of it like you are a person named Java, and your client is trying to register a variable with you, so that you yourself will decide how to update and when to update it (because you are professional, and efficient). Now, you will register this variable and provide a mutator method to user, so that they can mutate the state. Whenever the state is mutated, however, it is your responsibility to update it. In the example above, react is behaving just like java, and we are the user who want to register a react state such that it will be updated through partial-re-rendering. 

### What is `useEffect()`

useEffect() function is a react hook that we can use to fetch the data, and it happens after the first rendering.

Now, we have to ask ourselves, why not just fetch the data inside the component, but use a hook function? Well, if we choose to fetch data each time, then it you would wait a long-long time. It usually happens that a lot of the time react re-render some components not because the data is updated, but that style is updated. In such cases, fetching data wouldn't be necessary, but a waste of time. 

Thus, we should have the useEffect function, who only execute its function body after the rendering is done. Then, react will decide when and how to update the page.

The mental model that we should have is that every fetch data must trigger a re-render, but every re-render may not need a fetch - some of the re-render has nothing to do with the data.

### What is `async` function
Async keyword will mark a function as being asynchronous, meaning the function might have to wait sometimes. So now javascript knows to pause rendering for data, block UI, and wait for promises.

### Why use `async` functions?
When fetching data or performing any asynchronous operation, we often want to _pause_ the function until the result is available. We use the `await` keyword to do this. `await` pauses the *current async function* until the Promise resolves and then resumes the function with the resolved value.

Because `await` can only appear inside an async function, any function that uses `await` must be marked with the `async` keyword. Marking a function as `async` tells JavaScript that this function may pause and resume, and it also guarantees that the function will always return a Promise — even if it returns a normal value.
### Concurrency and parallelism

Concurrency is doing many things at the same time by switching between their threads and context, we are actually doing one thing at one exact time, but parallelism means we can actually have multiple threads and run them at the same time.

Now, different languages have different rules on this aspect, but we should clarify the differences between "language" and "runtime":

language is the rules, like laws, it only defines how things can be executed
runtime is the government, who actually execute things.

Thus, JS language itself is concurrent, meaning that it has a single main thread, but when executed, the runtime will decide if it can run multiple threads.

On the other hand, C language can have multiple threads, but again, the concurrency or parallelism model is dependent on the runtime.

Notice runtime can ask for multiple threads. Language like JS is concurrent, but JS runtime can be parallel. An important example of how language rules are different from runtime is react. In react, we can define how to execute a program, for example, render this and console log this. But the runtime of react decides when and how to render and console log, thus, it often make console log micro and render macro, and execute the micro first then macro, even if we put the order in code like this:

```Typescript
useEffect(()=>{

});
console.log
```

Take away:
language defines what must happen,
and runtime will decide ways to satisfy those things.
### execute order of `fetch()` and micro/macro assignment:

Micro typically run first as higher priority, and macro always execute only when all the micros are done. fetch() function will request a micro after the promise is resolvede.

### Unidirectional and data flow

Unidirectional data flow means state lives in a single place, and data always flows downward from parent to child. Children can send events upward through callbacks, but they never send data upward. This keeps the data flow predictable and one‑way.
### JIT (just in time), interpreted, compiled languages

compiled languages are compiled before the program can run, great for static languages like C, C++, rust

interpreted languages are interpreted line by line when running, great for dynamic languages like python and lua

JIT languages are interpreted but compiled for the parts that are frequently used for optimization purpose

Think of them like: 

Giving a speech:
Compiled: translate English to Spanish before the speech, and speak Spanish in speech.
Interpreted: speaking English, but having a live translator translate to Spanish
JIT: speak English but also use a live translator, when some phrases are important or frequent, they are pre-translated before the next time they are translated again to ensure efficiency.

### `HydrateRoot()` and `createRoot()`

createRoot() renders everything, while hydrateRoot() keeps the server-rendered static DOM and only activates the dynamic parts, making it much faster.

### React typing and deconstructing

#### Brief

why do we see patterns like this:

```TypeScript
{x}:{alpha:string}
```

Now, the {x} part, is of following principle:

```Typescript
function Emojis({ data:var1 }) { ... }
```

is equivalent to 

```Typescript
function Emojis(props) {
	const data = props.var1
}
```

because JS code { data } deconstructs the props and give it to a local variable called data.

Now, lets view this in a different scope:
the expression:

```TypeScript
(parameterPattern) : (typeOfThatPattern)
```

This alone reveals the structure of how parameters are deconstructed and type marked,
and lets see an example:

#### Example:

```TypeScript
function CompA({x:var1}:{x:typeT}){}
```

is say that function CompA is taking a parameter, which is {x:var1}:{x:typeT}

the first {}: deconstruct the props
the second {}: object

so together, they convey:

{x:var1} - > "we extract var1 from props, and assign it to a local variable called x"
:{x:typeT} - > "the props we received, is of type object, and this object has an attribute called x, which is of typeT"

#### Take away:

we must see that the {} and : have very different meanings in different positions. This is because they are of different languages!

The first {} is JavaScript, which is deconstructing props and extract var1 and assign to local variable x. 

The second {} is TypeScript, where :{} is saying this is of type object, because {} is an object in TypeScript, and that :{x:typeT} means that this object has an attribute x of typeT.
### Diff btw `useEffect(()=>{},[])` and `useEffect(()=>{})`

the list followed by arrow function is a dependency list, which means that this piece is dependent on the following things. React will render this piece only if the things in dependency list change, but since in this case the dependency list is empty, react only render this piece once, and update it when something else triggered its re-render (for example, the re-render of its parent).

so this useEffect(()=>{},\[\]) means that this function depends on NOTHING.

However, doing useEffect(()=>{}) means something completely different semantically, this actually means that it depends on everything. So if anything in this component happen to change, this will always be re-rendered.

### `useContext()` hook: 

the context sets up a container, and any component use that context can mutate the values inside, so that other components using the same context can respond.

Or, alternatively:

Context is a shared container that many components can access, as long as they are rendered inside the Provider that supplies the value.

```TypeScript
const contextA = createContext();

function CompA(){
	return (
		<contextA.Provider 
			<styled componentX/>
		/>
	)
}
function CompB(){
	return (
		<contextA.Provider
			<styled componentY>
		/>
	)
}
```

In this case, both componentX and componentY can use the values inside the contextA.
### What does the following code of `createBrowserRouter()` mean: 

```TypeScript
const router = createBrowserRouter(  
    [{path:"*",Component:Root}]  
);
```

createBrowserRouter() is a function that defines all the routes of your website, it takes an array of route objects, so the default syntax is as following:

```TypeScript
const router = createBrowserRouter([
	your code goes here
]);
```

Now, we pass in the route objects, route objects have multiple fields (like errorElement, handle, id, etc), but in this example we are only going to fill two of them: path and Component.

```TypeScript
const router = createBrowserRouter([
  { path: "/", Component: Home },
  { path: "/about", Component: About },
  { path: "/contact", Component: Contact },
  { path: "*", Component: NotFound }
]);
```

The code above defines four routes. React tries to match the patterns of routes one by one, and if it sees one, for example, the default / , then it renders Home. On the other hand, if it sees no /, /about, nor /contact, then it matches with \*, which means anything. So it means if nothing from above is matched, then we match this path to NotFound page. Think of it more like an if-else structure.

We can also do children of a route, which is like following:

```TypeScript
const router = createBrowserRouter([
  {
    path: "/",
    Component: Root,
    children: [
      { index: true, Component: Home },
      { path: "projects", Component: Projects },
      { path: "resume", Component: Resume }
    ]
  }
]);
```

where, only if the parent is matched, react will consider to match its children.
Notice that when the routes in children match, the Root and a children component (the one that has a matching route) will be rendered at the same time.

### Index field of a route object

In react, we can often see routers like this:

```TypeScript
const router = createBrowserRouter{[
	{
		path: "/",
		Component: Root,
		children: [
			{ index: true, Component: Home }
		]
	}
]};

```

In here, the index: true means that it serves as a default page, meaning that if the parent route matches exactly, render this Home. Notice that we can only assign true to index, or otherwise delete the index field.
### What is Parameterization? 

Parameterization means making code reusable by allowing it to accept parameters that change its behavior.

In react, it is common that we make a component function take parameters to change its behavior every time we call it on different parameters to reuse the code.

### What does it mean that we will have to memoize the prop if the component is parameterized and the prop must be updated? 

It means if a parent passes a new function or object to a memoized child, the child will still re-render unless you stabilize (memoize) that prop. 

This is because that in every render, when we pass in an object, they could be of the same content but different memory location. But React only compares if old-props == new-props, which evaluates to false because they have different references. 

Seeing that, we should use useMemo(), because it gives us a better way to compare the old and new value such that when the object passed in doesn't happen to change in content, we don't re-render the component.

```TypeScript
const config = useMemo(() => ({ darkMode: true }), []);

useEffect(() => {
  console.log("ran");
}, [config]);
```

In such case, we can see that config will be an object of different reference but since we used useMemo, it evaluates to the same, if we don't change its content, thus it doesn't trigger a re-render for useEffect().

#### Take away:

Since react re-generates all objects in a component, when this component is re-rendered, even the objects have the same fields, they now have different reference, which still results in a re-rendering in react because oldValue != newValue, since react compared them by reference, since they are objects and we didn't define the way to compare them. 

useMemo(), on the other hand, returns the same address (reference) unless the content of an object changes. This reference is stored in React's hook memory slot. Thus, we don't have the situation where the object passed into a component keeps changing its reference, avoiding re-rendering due to the change of reference that causes oldValue != newValue when checking the dependency list.
### How is pnpm deployed, how is it different from using npm? 

Generally, let's ask how are react projects deployed at all. 

Firstly, the react project is built, leaving only static code, like JS files and HTML files, then the server would try to host them. However, having static code doesn't mean the execution is static, the browser still runs JS logic and make the rendering dynamic. 

Thus, it seems to be clear that we use npm to build the project first (*convert it into static code, for example, when we run build, we compile those TSX files into main.js and handle CSS and resolve imports, etc*). Then, we deploy it to server, who runs the code. 

Now, npm is a tool that we can use to build the project, and that pnpm is also just a tool to build the project, they are just compiling the code and making the project static. The difference between pnpm and npm (different management: one uses symlink to packages and one installs all packages in a project) doesn't matter here, they only matter when managing the packages before the build. 

### How to prevent vercel deployment picture lost, how is importing an image and use the img tag with a src different? 

Vite only bundles images that we imported. When we use 

```HTML
<img src="A/B/C"/>
```

, Vite actually uses hashed paths which is different from the literal path, resulting in 404 errors. For example, after hashing, the path to img can be something like 

```
/A/B/pic.3f2a1c.png
```

and using path "A/B/C" can't find it correctly.

Thus, what we can do to resolve it is 

```TypeScript
import imgUrl from "A/B/C"
const function ComponentA(){
	return(
		<img src={imgUrl} />
	);
}
```

Here, the path is copied and added to the module graph, and after the file names are hashed, the path imgUrl is re-written such that is matches with the correct hashed file, so that we can find the picture as is.
### How does `useEffect(()=>{},[])` cause infinite loop? 

Itself doesn't cause an infinite loop, but how we update the values of states or dependency list, together with useEffect, can trigger an infinite loop.

*KEY POINT*

State update can cause re-render because the state is updated, and the component that owns this state should be re-rendered. Effect dependencies, on the other hand, determines if the useEffect() block will be run after re-rendering.

#### Example1:

consider the following code:

```Typescript
const [state, setState] = useState(1);

useEffect(() => {
  setState(123);
}, [])
```

useEffect has an empty dependency list, meaning that it depends on nothing. But the state changes, which causes a re-render. Also, under strictMode, this runs twice, so it is re-rendered twice (not considered as an infinite loop). 

In the example above, the value state doesn't change after the first re-render (although, react will still schedule a re-render since we try to mutate the state using setState()). The dependency list is also empty so it doesn't trigger a re-render. This code runs twice only because of the strict mode. 

#### Example2:

consider the following code:

```Typescript
useEffect(() => {
  setState((prev)=>{prev+=1})
}, [state])
```

here, it causes infinite loop, because we keep updating the state which causes re-rendering, but re-render updates the value, which cause further re-renderings, resulting in infinite loop. 

#### Example3:

consider the following code:

```Typescript
useEffect(() => {
  setState((prev)=>{prev+=1})
}, [])
```

here, the state is updated once, which causes one re-render. However, since useEffect doesn't depend on anything, unless some other things trigger the re-render of this component (for example, the re-render of its parent), it will not re-render again and won't call the setState() the second time. Thus, this doesn't cause an infinite loop on its own: it only runs twice because of the strict mode. 

### What is mounting? 

Mounting is the process of calling component functions, inserting them into the UI tree, inserting the DOM, running useEffect, etc, FOR THE FIRST TIME. 

So, it is like the "initialization" of the components. 

### What is `useParams()`? 

useParams() is a hook that is used to extract the dynamic segment from url, for example, from the code below:

```Tsx
<Route path="/users/:id" element={<UserPage />} />
```

the 

```
:
```

is a prefix that defines the following content to be dynamic segment. 

#### Example:
if we have url

```
<Route path="/courses/:courseId/lessons/:lessonId" element={<Lesson />} />
```

and in reality it is rendered as: 

```
<Route path="/courses/123/lessons/124" element={<Lesson />} />
```

, then react router should construct (and also at any time the route changes, it should construct a new object):

``` TS
{ courseId: "123", lessonId:"124"}
```

, which we then can query by 

```TS
const { courseId, lessonId } = useParams();

// courseId = "123"
// lessionId = "124"
```

Notice that the useParams() can only extract the route from the same component where itself is in. 
### How does JS insert values into template literals in CSS that uses JS variables? 

When we do 

```TS
const size = 20;
const sty0 = styled.div`
  .box {
    width: ${size}px;
  }
`;
const sty1 = `
  .box {
    width: ${size}px;
  }
`;
```

, JS/TS first sees the string, and evaluate variable size, then convert it into a string, and construct the final string sty0 and sty1, then the CSS-IN-JS libraries actively injects this into the DOM.
### How to use the for loop in a JSX (a component) in Next.js? 

We can't use a for loop in a returned JSX/TSX.

This is because that JSX only allows expressions but not statements. 
This is because that JSX is declarative, pure, and expression based.
Thus, instead, we can use map() function, which represents a value that react can render. 

### In rewriting the style from MUI, why is it styled(x), instead of styled.x?

Because it is a function call, which takes x (a component) as import, and spits out a component as a return, specifically, in this format:

<div style='text-align:center; font-weight:bold'>
styled(Component, [options])(styles)
</div>

### In importing the packages, why is it sometimes `import x`, but sometimes `import { x }`? 

```TS
import x from y
```

```TS
y.ts:

export default function fun(){
	return x
}	
```

would import from the default export of y

whereas import {} imports the named exports  of y:

```TS
import {a,b,c} from y
```

```TS
y.ts:

export const a = 10;
export default function def(){}
export function b() {}
export class c() {}
```



### How does  `const Icon_API_KEY = process.env.Icon_API_KEY;` find the key even though It doesn't create a link toward the given file .env.local?

Before we write this line, Next.js already scans (automatically) through the dir and find all .env, such as .env.local, .env.development, .env.production, and inject them into process.env.

Thus, when we do 

```TS
const Icon_API_KEY = process.env.Icon_API.KEY;
```

, it knows which key we are referring to. Notice that for this to work, the .env file must be in the root of the project folder.

*Note*:
.env files are essentially just pure text files, not even md files, because this is intentionally to make them easier to be parsed. This keeps them simple, clean, and light weighted, like following: 

```txt
API_KEY = 12345
```

just Key  = Value, semicolons are not even needed.
### Pagination 

pagination is splitting a large chunk of data into smaller pages such that we don't have to load everything at once.

### `pnpm add`/ `pnpm install`,   and `npm add`/ `npm install`

pnpm and npm install would install the package into the node_module, like python
*notice that pnpm and npm install, if run without argument, then it downloads everything in dependency list, just like pip install -r, but with arguments (package names), it only installs those packages.*

```bash
pip install -r requirements.txt
```

pnpm and npm add would install the package into the node_module, and also add the package name into the dependency list, which is like pip install and then add the package into the requirements.txt

```bash
pip install <package>
echo <pacakge name> >> requirements.txt
```

### Spread operator `...`

in JS/TS, the spread operator expands an iterable object into separate elements from that object:

```TS
funcA(a,b,c);
A = [1,2,3];
funcA(...A)
```

now, doing the `...A` is essentially spreading the elements in A, and the last line in the code above is equivalent to:

```TS
funcA(1,2,3)
```

we need a spread operator when we know that the function call takes separate elements, but now an array. In such cases, a spread operator is very convenient.

However, if a function takes an array as input, then we don't have to spread it, we should just pass in the array.

```TS
funcA(Array:number[]);
B = [1,2,3];
funcA(B)
```
### what is the difference between `useParams()` and `usePathname()`? 

 `useParams()` gives us dynamic route parameters (the values from `:id`, `:slug`, etc.).
 `usePathname()` gives us the entire URL path as a string (e.g., `/dashboard/users/123`).
### How does react know to treat `b` inside `route="a/:b/c"` as a dynamic param, instead of rendering it literally as `"websiteA/a/:b/c"`?

React knows that `:b` inside a route like `"a/:b/c"` is a dynamic parameter because the colon (**`:`**) is a special syntax that React Router’s path‑matching algorithm interprets as a variable placeholder, not literal text.
### What is a CDN? 

A *CDN (Content Delivery Network)* is a globally distributed network of servers that store cached copies of your static content (images, CSS, JS, videos, fonts). When a user requests a file, the CDN serves it from the server closest to them, reducing latency and improving reliability.

Instead of every user contacting your origin server, the CDN handles most of the traffic by serving cached content from local edge nodes. This reduces load on your backend, lowers bandwidth costs, and improves performance worldwide.

### What is a fallback? 

A fallback is simply the secondary option, if the first operation is failed. 
# CS460 [[CS460|CS460]]
## Imp
### Why is it that if a transaction unlocks something, it can no longer request a new lock? (2-Phase locking)  

The problem of interleaving transactions is that they create invalid dirty reads and dangerous interleaves, and 2PL solves this by constraining that any transaction should only gain locks before it releases any locks.

*formally,*
Once a transaction begins releasing locks, it cannot create new dependencies, so its relative order with other transactions becomes fixed. Even though operations may interleave, the final schedule is equivalent to a serial one.

#### Example:

It is like a library, if we make sure that everyone borrow their book before they return any, then it wouldn't be situation where some returned and depend on others to return books, which can then create problems for serializability.

Thus, implementing 2PL makes it that borrowing those books are serializable.


### How to understand the differences between the ER model where there's thick line and arrow but placed differently
 
They convey very different meanings, for example, that A === R --> B,
means A is in relation with exactly one B

A <== R --- B, however, is different. It means 
1. every B is in relation with at most 1 A
2. every A is in relation with at least 1 B

### In DBMS where multi value is possible, is it still better to do a separate table for M:M?

if multi value is enabled, it might still be more efficient to do a separate table
Also, even in such a system where multi value is enabled, it is still possible to have a ton of NULL values. Now, as we see that null values don't actually occupy much space (other than the offset of -1) in database, it is still better to do a separate table to ensure the correctness of our database.

### Yet a separate table could occupy more space than a bunch of nulls in a single table, would it be worse?
 
It is really just a design choice, if we value space first, then we should consider doing merge to those tables, otherwise, it is logically better to use a separate table.

### Does the order of column and row of JOIN matters?

Technically, no. They still preserve the same relation even after changing the columns or rows. However, it is, most of the time, kept the original order in order to maintain the readability of data to human (we prefer to read in their original order when doing A JOIN B). Also, it is simply the convention.

### What are the differences between `FROM x,y` and `FROM x JOIN y`

```SQL
FROM a,b
```

and

```SQL
FROM a JOIN b
```
?

FROM a,b is always going to create a cartesian product, while a JOIN b is skipping the cartesian product, creating the inner join directly

Also, if we do JOIN without joining condition, then it would produce a cartesian product, as if we did FROM a,b

### What is the difference between `GROUP BY name, id` and `GROUP BY name`?

Group by name might turn two rows into one row if they have the same name, and group by name and id can help distinguish them and treat them like different subgroups. 

Now, we might also ask, then why not just group by id? since id is uniquely identifying each row? Well, it is actually due to a constraint in SQL. See the next question to get details.
### Why is it that we can't select name if we do group by id?

because SQL requires that every non-aggregated column in SELECT must be **functionally determined** by the GROUP BY keys. Which means if we only do GROUP BY id, then we can't get the name in the row that we are looking for.

This is because when we group by something that can't uniquely separate each row, like 
```SQL
SELECT id
FROM Person
GROUP BY DateOfBirth
```
, SQL doesn't know which id to pick for each subgroup, so it refuses to let us select a value that is not in the GROUP BY clause, which helps to uniquely assign the value of an attribute to each subgroup.

Now, we might also encounter this case:

```SQL
SELECT name
FROM Person
GROUP BY id
```

where id uniquely identifies each row, but sql still refuses us to select the name, because sql doesn't know using id in group by clause just uniquely identifies each row, so it still struggles to pick a name for each subgroup. Imagine, if id is not guaranteed to uniquely identify each person, then we wouldn't know which name for each subgroup either. 
### What is the difference between the following? 

Given the intention is to select students who have never taken CS460

```SQL
SELECT Student.name
FROM Student
JOIN Enrolled ON Student.id = Enrolled.student_id
WHERE Student.id IN (
	SELECT Enrolled.student_id
	FROM Enrolled
	WHERE Enrolled.course_name != 'CS 460'
);
```

```SQL
SELECT Student.name
FROM Student
JOIN Enrolled ON Student.id = Enrolled.student_id
WHERE Enrolled.course_name != 'CS 460'
```
 
There's no practical difference between them and, notably, they are both wrong.
If the intention was to select the students who have never taken CS460, 
then neither of the query would work.

This is because in both queries if a student happen to take CS460 ONLY, then their student id will not be included. However, if a student happen to take both CS460 AND another course, their ids are still going to be recorded, because when the SQL reads the line where the same student takes another course, say, CS111, it will be like "oh, this is not CS460, lets add this id into the result". This is partially because of this query logic can't exclude the student who has EVER taken CS460 at least once.

The correct answer, on the other hand, would be to consider doing a complement, where we select the students have taken at least once CS460, record their id (which, in this case, we can name this set S), and select those student who have id that is NOT in set S, and now we can get the students who have not taken CS460 even once.

query example:
```SQL
SELECT s.name
FROM Student s
WHERE s.id NOT IN (
    SELECT e.student_id
    FROM Enrolled e
    WHERE e.course_name = 'CS 460'
);
```

### how to adjust the rows if the `varchar` exceed the original length?

It is usual that when we store {name, id} in the table and name is of type varchar(70), though every element in the table is currently only of length 5.

In this situation, increasing the length of the first row would likely cause the row to be shifted (it is not the name itself, but the whole row). 

### Offsets in front of a row can tell the computer where each data in this row is stored, but how does the computer know which row to look at

Offset tells the computer where each data is in the table, yes. The fact is, it simply doesn't tell the computer where the row is: we use a something different for addresses of rows, which is called a row directory. 
Thus, think of it like a relative address relative to the address of the row, not the absolute path.
### It seems that we can still use the following as intended even after `GROUP BY`:

```SQL
COUNT(*)
GROUP BY rating
```

yes, this might seem wrong when SQL groups everything and collapse each group into one row, but underneath the hood, SQL still keeps the original data structure, which is why if we use the clause above, it should still return the correct number of rows in each subgroup.

It is like throwing those rows into several buckets, and count the rows inside each bucket.
### Hashing method $\log_2$ is confusing, why calculate $\log_2$?

The notation $\log_2$ in computer science is confusing, true. In fact, $\log_2$ doesn't mean calculate the logarithm for this number, but to represent this number in $\lceil\log_2 n\rceil)$ digits in binary (bits), where n is the original number. In this case, $\log_2$ doesn't tell you what is the binary, but tells you how many binary digits are needed to represent this number in binary.

### The mathematical fact behind how to find the row to rehash (the method: ignore the leading binary bit and find the corresponding row with that binary bits)

bucket has to wait for some bucket whose number is its number that has a one before it… for example, 00 bucket has to wait for 100 bucket to be appended, and then itself can be rehashed. Mathematically speaking, their row number is of the following relationship:$$new = old + 2^m$$, where m is the current number of digits.

This can be explained: prepending an 1 before the row number gives us $+2^m$, since we actually increment the number by $2^m$, it is like if we are using decimals, prepending 1 would increment the number by $10^m$, but since it is binary, we are using $2^m$. 

The remaining bits don't change, it is only prepended by 1. Now, since the remaining digits don't change, and that they are incremented by $2^m$, which is why we can confidently say that **$new = old + 2^m$

### But it might be that it is not the fullest bucket being rehashed each time, according to this rehashing relation?

Yep, linear hashing should rehash those previous buckets in a linear way. This is to say, each time we create a new bucket, it is NOT guaranteed that the fullest bucket gets rehashed. Every bucket has to wait for its mathematical partner: $new = old + 2^m$, and if there's a full bucket overflowing, we put the data into overflow page. But in long-term, we can see that the situation of this being less as we introduce new buckets.
### How is hash table better than the B tree in large dataset

Because hash table provide $O(1)$ in most operations while B tree gives $O(log_n)$ in most operations. For large dataset, hash must be way faster.

Now, it should also come to our mind that in some cases B tree, especially B+tree is better than hash table in a lot of cases, because it is better in: 
1. range queries
2. sorting
3. datasets where it is hard to make a good hash function
4. ...
### Do we actually store the # when append it to the end of a varchar?

Yes, if we are doing it in fixed length record.

### Why do a key-value pair

A key value-pair can separate the schema and improve the model: 
say that we have a column that stays for null for most tuples, we might want to 
just turn it into a separate table, using a foreign key to link to the id, so that it prevents a long tuple in our table and prevents a lot of nulls.

```
| id | nickname | middle name |
| #1 |   null   |     null    |
| #2 |   rual   |     null    |
| #3 |   null   |     null    |
| #4 |   null   |     daka    |

into 

nick name:
| id | nickname |
| #2 |   rual   |

middle name:
| id | middle name |
| #4 |    daka     |
```

This conversion doesn't save much space (nulls don't consume space but offset -1 does consume some tiny space for each record)

but this would increase the correctness and efficiency of our model significantly,
in that we read less offsets to get the length of data, and we encounter a lot less nulls.

*schema evolution*

This is one of the main reasons why we do key-value pair.
if we want to update the table to add or remove an attribute, the DBMS tries to lock the table and rewrite some of the values, causing overhead. But having some attributes as separate tables and using them as key-value pairs avoid these overheads and make those table-wise operations more efficient.

### For key-values, if the key is stored else where, how can -2 indicate the exact location?

It doesn't, we have to think of -2 not as a pointer but a signal, it is telling you "the values are stored somewhere else."

So when we see this column full of -2, we can know that there's such a relationship, and that we know immediately that we need to check another table to see their value.

The storage engine sees –2 and checks the column’s metadata:

- If the column uses **overflow pages**, it reads the page pointer stored in the field.
- If the column uses a **key–value indirection table**, it reads the key stored in the field.
- If the column uses **dictionary encoding**, it reads the dictionary index stored in the field.
### Diff btw `//course[@pid=x]` and `//course/@pid` 

the first query selects course elements whose attribute `pid` has value `x`.
the second query selects the `pid` attribute nodes of every `<course>` element.

notice that  `//course/@pid = x` is not a selection, any predicates should be within `[]`

### Conflict serializability and serializability

Conflict serializability is stricter, that requires the schedule to be transformable into a serial schedule by swapping only non‑conflicting operations. But serializability only care about the result, if the result is the same for the serialized and unserialized transactions, we call it serializable. 

Thus, $$\text{conflict serializability} \subset \text{serializability}$$

#### Note

W(A)

Because in this form all writes are *blind writes*, so that the read value doesn't matter, we can have a ton of reads but they don't affect the write, thus ensuring the serializability.

Conflict serializability, on the other hand, is more rigid, it treats every write as a potential to logical error, as if it can behave like a write based on previous value, like W(A = A+1)


### Conflict serializability is a sufficient but not necessary condition for serializability, why? 

Conflict serializability tests whether the schedule’s operations can be reordered into a serial order by swapping only non‑conflicting actions, ensuring the logical effect remains unchanged.

Whereas the serializability only tests whether the schedule's operations can be reordered into a serial order to produce the same result.

%% 
Take away:
Conflict serializability is a subset of serializability, thus we say it is a sufficient but not necessary condition.
%%
### Serializability, recoverability, and cascadelessness 

In my own words:
#### Serializability 

Serializability is the ability to execute transactions one by one in a specific order, without interleaving yet produce the same effect as the original state (when they stay interleaving)

#### Recoverability:

Recoverability solves the following question:

```
A transaction commits based on data that later turns out to be invalid.
```

Thus, we must make sure that when a dirty read happens, the transaction that provide the corresponding write must commit before the transaction that provide the read. 

#### Cascadelessness

Cascadelessness makes it possible to not have to roll back other transactions when we abort one transaction. To ensure the cascadelessness, we must make sure that no dirty reads happen, so that we don't have to worry about the invalid read value, and thus don't have to roll back other transactions if one transaction is aborted.
#### Note

For cascadelessness, we shouldn't be reading dirty values, while for recoverability, it is ok to read the dirty value, but thta the transaction that provides that write must commit before the corresponding dirty read.
### Does recoverability and cascadelessness imply the other?

$$
\begin{gathered}
\text{Cascadelessness} \to \text{Recoverability}\\
\text{Recoverability} \not \to \text{Cascadelessness}
\end{gathered}
$$
This is because any dirty read destroy cascadelessness.
But transactions can still be recoverable, given that the corresponding transaction that provides the write to the dirty read commits before the transaction that provides the read to the dirty read.
### If a transaction is the only holder of `sl(A)`, for it to gain `xl(A)`, do we have to unlock sl(A)? 

No, you don't have to unlock it first, and acquiring a lock after unlocking might offend 2PL. Actually, this is called an upgrade to the exclusive lock. So instead of release the shared lock, we update it to be an exclusive lock.
### How does a  strict 2PL guarantee both conflict serializability and recoverability?

we can see that under classic 2PL, the following situation might happen:

T1:  XL(A)
T1:  W(A)
T1:  U(A)        ← releases write lock early
T2:        SL(A)
T2:        R(A)  ← dirty read
T2:        C       ← commits based on uncommitted data
T1:  A              ← aborts


, where, T2 essentially conducted  a dirty read, which means the recoverability is harmed.

Now, ensuring the Strict 2PL means that every transaction must hold a lock until it commits or aborts, and only after committing would it be able to release the locks. This ensures that no dirty read can happen, which is sufficient for recoverability.



### In a system with strict 2PL, we usually request an update lock when we are going to upgrade that lock into exclusive, but how do we predict the future? how do we know when to request a shared lock and when to do an update lock? 

Before we talk about the answer to this question, it is essential to realize that human interaction with DBMS operations are different, in fact, they are: 

<div style="text-align: center; font-weight: bold;">
Interactive Sessions vs Deterministic Transactions
</div>

These are *not* treated as transactions by the DBMS. They involve unpredictable delays — a user might:

- click “view balance,”
- think for 30 seconds,
- then click “transfer.”

The DBMS cannot hold locks (especially update locks) across these gaps, because doing so would block other users and destroy concurrency. So each user action becomes its own short transaction, and the DBMS never assumes that a read will be followed by a write.

Deterministic transactions, on the other hand, are like system update, automatic deduction, ... etc. They are deterministic, and once DBMS sees the code, it simply knows when it needs to request an update lock - if in the code an item is first read and eventually updated.


### In a fully distributed locking system, why do we lock w > n/2 when writing?

It guarantees the conflict serializability, and prevents the following situation:

if we have 6 copies of item A,
Transaction alpha can request exclusive locks on A1, A2, A3 
Transaction beta can request exclusive locks on A4, A5, A6 
and now we don't really have a global exclusive lock on item A, since two transactions can have their exclusive locks on different copies of A at the same time. 

however, if we require global lock to be that number of local exclusive locks > n/2 (n = # of items), the fact is, we can no longer have two distinct transactions requesting a global exclusive lock on the same item - and it guarantees the conflict serializability. 
### In a primary copying locking system, why do we not lock w > n/2 when writing? 

In the original schema, we require that w > n/2 since that we want to guarantee that no two transaction can gain the global lock on a single item at the same time. However, since in the primary locking system, we have a single machine that controls all the locks for an item, such that it automatically guarantees that no two transactions can get a global lock on an item, because as the second transaction tries to get the locks, it would be a reject from the machine.

### If one item is locked and written by $T_{i}$ and then released and locked and written by $T_{j}$, in a fully distributed locking system, we should still follow $r > n-w$, yet how to determine $w$ here? Does the system just always go with the last number of writes?

The main confusing is that, I thought $w$ is a variable that is determined at the start of transactions, but in fact, it is a constant, which is restricted by the formula $w> \frac{n}{2}$.

Now, remember in distributed locking system, because of the voting mechanism, we ensure the inequality $w > \frac{n}{2}$ and $r > n-w$, since that $w$ and $n$ is a constant, $r$ is also a constant.

Thus, no, it doesn't even care about the last number of copies written.
### What is a context variable in DB? 

In a distributed DB, a *context variable* is any piece of metadata that must be carried across nodes, replicas, or shards so that:

- reads see the correct version    
- writes apply in the correct order
- transactions remain consistent
- replicas converge
- queries execute with the right semantics

In other words:

> **A context variable is state that must travel with the request so the system behaves correctly across machines.**

### Why need a second mapper ? (Pset4) 

Even the first mapper + reducer combination has written the information of subtotal into the document, it is a problem that each line has a line index, which can't uniquely identify a given collection of tasks, or Line numbers create separate reduce groups. Thus we can do a second mapper, which maps all those line numbers into C, just an arbitrary string or number that can group them together.

for example, it converts
line1
line2
line3

to 
c
c
c

Thus, when the second reducer sees this, it knows that the information it is looking for are just any line with a c in front

### In MongoDB, if we have `$count()`, why use `{$sum:1}` at all? 

`$count()` is useful when counting the documents, while `{$sum:1}` is useful when we are at a grouping stage inside a pipeline, such as the following:

```JS
db.users.aggregate([
  { $group: { _id: "$city", totalUsers: { $sum: 1 } } }
])
```

### How does  `{$sum:1}` in  `$group{_id:x, count:{$sum:1}}` work underneath ? 

We should not try to read compact expressions like `{$sum: 1}` literally. Just like `[count, setCount] = useState(1)` in React or `list = []*10` in Python, these are high‑level abstractions that hide a lot of underlying machinery.

`{$sum: 1}` is not “sum the number 1.” It is an instruction to the `$group` engine:

> **Initialize a counter for this group, and for every document that belongs to this group, increment that counter by 1.**

```python
count = 0
for each document in this group:
    count += 1
```

But of course, we can also count by variables, example is as the following:
#### Example1:

```JS
db.movies.aggregate([
  { $group: { _id: "$year", revenue: "$earn" } },
  { $group: { _id: "$x", rev: { $sum: "$revenue" } } }
])
```

### Can `$unwind` work only on arrays ?

No, `$unwind` can work both on arrays and single values. If the field is a single value, it just treats that field like an array of length 1, and expand it as usual. However, if the field is missing or evaluate to `Null` in some documents, then it is dropped there. 

### When doing `$group{}` on an object or array, does mongoDB's JS compare all the internal values?

In MongoDB, *every document stores the full object*, not a link or pointer
Thus, yes, when we do the `$group` operation, mongoDB's JS can compare between the values passed in, even when we are grouping by an object, or even grouping by arrays.

The Mongo DB stores data in the form of BSON, thus, when comparing, it compares the actual bytes of the objects and even arrays, allowing us to group by them without worrying about the classic error of comparison by address, which occurs in many languages, like JS, python, etc.

Mongo DB is but a special case in many ways that DBs store the data, for more, refer to [[CS QUES#How do DBs store the data? Are there addresses, or do they only store the actual data ?|How does DBs store data]]

### Behavior of multiple `$unwind{}` 

Multiple unwinding is in its core the cartesian product of the unwinders. 

#### Example1:

If we have 
a = \[1,2\]
b = \[x,y,z\]

then doing `$unwind{"$a"}` should first produce:

```
{ a: 1, b: \["x","y","z"\] }
{ a: 2, b: \["x","y","z"\] }
```

Now, remember the unwinding for variable is done, and now we should proceed to unwinding b, which should produce the following:

```
{ a: 1, b: "x" }
{ a: 1, b: "y" }
{ a: 1, b: "z" }

{ a: 2, b: "x" }
{ a: 2, b: "y" }
{ a: 2, b: "z" }
```

### If a log record goes ahead than the actual change, does DBMS delete it when the actual change is aborted(rolled back) ?

No, When DBMS is using WAL (Write ahead logging), it records every operation, and when an operation is rolled back, instead of rolling back a log, the DBMS writes Compensation Log Records (CLRs), which records how the DBMS rolls back the operations. For example, if an operation is changing the value from a to b, then the CLR would be from b to a for that operation.

A CLR describes the _undo_ of a previous action and is itself *redo‑only*, meaning it can be reapplied during crash recovery.

Remember, if a DBMS is using WAL, it can only append the log to the current logging, but not change the written logs. 

### In redoing the changes, why compare with the OLSN, instead of record LSN?

Because if the `OLSN = on disk datum LSN`, it means that the data has the old value, hence, it needs to be updated to the newer value. 

Think of it like that the version number indicates that the on-disk version is an older version, and thus needs to be updated.

### pset 5: In comparing the year lexicographically, why does `db.people.count({hasDirected:true, dob:{$gte:"1976"}})` and `db.people.count({hasDirected:true, dob:{$gte:"1976-1-1"}})` produce different results? 

This is in particular because the DB contains both `xxxx` and `xxxx-xx-xx` formats for the field dob, and comparing by different strings certainly results differently.

# CS506 [[CS506|CS506]]
## Midterm
### Midterm1 review on the incorrect ques: 

#### Q8

Adding a single data point can flip the correlation of an entire dataset

ans: *true*, because if we have a line of y = x, but then adding a point that contribute hugely and negatively to the line, like (1000,-1000), it is possible to make the correlation flip from positive to negative

incorrect reason: i thought "flip" means flip the value as is, like from 0.5 to -0.5, which is impossible.
#### Q16

At each stop in Lloyd's algorithm, if the cluster assignment changes, then the sum of the variances of each cluster becomes smaller. 

ans: *true*, imagine after initialization, if there's only two points  (k = 2), for example, u and v. Then u must absorb all points that are closer to u than to v, and v must absorb all points that are closer to v than u, this step necessarily increase the variance because now the cluster includes more points that are further from the center.
#### Q26 

if we transform the coordinate of each point into their distance (Euclidean distance) from the center of this set, then the one-dimensional data should capture the three clusters cleanly

#### Q28

ans: *D*

incorrect reason: careless

#### Q38

Decreasing min_pts and increasing $\epsilon$  in DB-Scan might increase the number of noise points. 

ans: *false*

incorrect reason: careless mistake
#### Q42 

The Expectation Maximization Algorithm behind GMM is guaranteed to converge to a global maximum after a finite number of iterations.

ans: *false*

explanation: EM is not guaranteed to find the global maximum, and it is not guaranteed to converge given a finite number of iterations. *Most importantly*, EM algorithm finds local maximums but not global ones - EM is somehow limited by the initialization, for example, the $\mu, \pi,  \text{and } \sigma$, (note that we sometimes initialize it using K-means), and EM may or may not find the global maximum from the given initialization. But it finds the best from the given initialization, thus the local maximum. 

#### Q46

Ignoring computational prevision, the Expectation Maximization Algorithm behind GMM will never decrease the likelihood of the data after an EM step:

ans: *true*

reason: EM never decreases the likelihood because each EM iteration maximizes a lower bound on the log‑likelihood (the ELBO). The E‑step tightens the bound, and the M‑step maximizes it. This guarantees that the actual likelihood is non‑decreasing at every iteration.
#### Q48

The Expectation Maximization Algorithm behind GMM tries to find the parameters of the normal distribution that maximize the likelihood of the data

ans: *false*

reason: it is trying to maximize the likelihood of multiple distributions (multiple gaussian mixture models), not just one.
#### Q49

A sihouette score of a point is the scaled difference between its average distance to other points in its cluster to the minimum average distance to points in other clusters.

ans: *false*, it is not average distance but the minimum distance. 

incorrect reason: didn't remember
## General
### $(x-\bar x)$ or $(y-\bar y) = 0$ can result in $0$ correlation, but what about those graphs where the dots are scattered around?
 
This is because the single dot can only contribute a bit to the overall correlation, remember that the correlation formula is the sum of all the variance of those dots, and for a graph with scattered dots, it could be possible that each dot contribute a tiny positive or negative correlation to the sum, thus result in a non-zero correlation overall.

The correlation may still be very close to 0, though.

### how to identify outliers mathematically?

A common method is to use the standard deviation, although it is kinda prone to error.
You see, outliers themselves can lift up the standard deviation and thus make it easier for itself to be included in some constant * deviation. Thus, we have some other more robust methods for detecting them, such as Median + MAD (Modified Z‑score) or IQR (Interquartile Range)

### Inequalities in distances

Now available on CS506 [[CS506#^inequalitiesInDistances]]

### why distribute penalty $\lambda$

We distribute the penalty $\lambda$ because regularization is about controlling how complex a model is allowed to become. The loss has two parts: the data‑fit term and the complexity penalty. $\lambda$ determines how much we care about simplicity versus perfect fitting. By distributing the penalty across parameters, the model is encouraged to keep all weights small instead of letting any single parameter grow too large. This prevents overfitting and improves generalization.

### would Lloyd's algorithm on k means always converge?

Yes, it always converges, but I am not able to prove it currently

### If there exist two points that happen to have the same distance with each center, how do the algorithm assign it? And this can also happen that although that they have the same distance, after assigning to one of the clusters, it is fixed, why?

This is very common, and in fact, k-means using lloyds algorithm doesn't have a mathematic tie breaker. Thus, it might be common to use some typical tie breakers, like randomly pick one, pick one that appears first in memory, pick in index order, etc. 

point is fixed after assignment is a good observation that has to do with 2 facts:
1. How it must be "fixed": Lloyds algorithm naturally always converges, so every point must be fixed at the end
2. Although a point has the same distance between several centers, once assigned, it changes the position of the center that it is assigned to, like pulling that center towards itself, which is why after assignment, it seems to be fixed.

### How do we do differentiation with $\sum$

see in [[Math Q#Calc| Calc]]

### Is Lloyd's algorithm convergence unique?

The initial state matters.
if given the same centroids, the result must the same unique one, there shouldn't exist multiple convergence result given the same centroids.

However, if the initial state (centroids assignment) is different, then it could render multiple different results.

This tells us that Lloyd's algorithm is 
1. Not unique
2. Not guaranteed to be optimal
### Definition of dendrogram

(AI answer):
A dendrogram encodes three things:
 1. The nested grouping structure
It shows which points or clusters merge at each step. Every merge is represented by a node in the tree.
2. The order of merges
The vertical axis (or horizontal, depending on orientation) shows the sequence in which clusters combine as the algorithm progresses.
3. The distance (or dissimilarity) at which merges occur
The height of each merge corresponds to the linkage distance:

- low height → clusters were very similar
    
- high height → clusters were far apart
    

This is why cutting the dendrogram at a horizontal line gives you a clustering: you’re choosing a distance threshold.

### The distance of centers - the average distance from center to each point in th cluster to their center, would this be a good distance function between clusters?

Dave used to have a thought about distance function that is rejected by himself [[Ideas#A wrong distance function]]

### If we use silhouette score as index to conduct k-means, would there be negative silhouette score in the silhouette score?

no, it converges but not guaranteed to be optimal

### Y-axis of dendrogram

The merge distance is what makes those dendrograms, it is from the result of different distance functions used, and is used as thresholds for dendrograms

### how to solve the following: 

Consider the 1D dataset: \[-2, -1, 0, 5, 6, 7, x\] . With k=2, what is the smallest value of x beyond which x will always be alone in its own cluster?  

*absolute value in inequalities*

for multiplying by a negative number, the inequality is flipped. Thus be extra careful when we have absolute value inside.
### Understanding geometrically: chain rule $Pr(A | B) = \frac{Pr(A \cap B)}{Pr(B)}$

Imagine that B and A are both squares. then $Pr(A \cap B)$ is the intersection of A and B
Then, this literally means:
Pretend we already know B happened. Now what fraction of those B-worlds also satisfy A?

### Law of total probability(LTP)

if a set of events $$\{B_1,B_2,\cdots,B_n\}$$ form a partition of the sample space, then the following rule must hold: $$Pr(A) = \sum\limits_{i = 1}^{n}Pr(A \vert B_i)Pr(B_i)$$
meaning, the probability of A happening is the sum of A happen given B_i happen for every B event from i to n. This is because set of events (or, sample space) B form a partition, meaning that some of the events in B must happen, and thus we can calculate the probability of A by summing up every A given B_i in the sample space.

*Every event in the partition of a sample space has a chance to happen, and that some of them (at least one) of them must happen in every experiment*

### how to: Log transform: $\log \prod = \sum \log$

The core property of $\log$ is that $\log ab = \log a + \log b$,
which is why if we do $\log \prod$, it is equivalent to do $\sum \log$

### how to: Operation $\prod\limits_{i} \sum\limits_{j}$

the operation $\prod_i \sum_j$ can be expanded to this form: 

$$\prod\limits_{i}\sum\limits_{j} = \prod\limits_{i}\left(\sum\limits_{j}\right) = \sum\limits_{j} \times\sum\limits_{j}\times \cdots\times\sum\limits_{j}$$

### If there exist a hard standard, like distance threshold, then why would there be probability to assign a point to a cluster? because it will end up being in some clusters (convergence). On the other hand, how are the probabilities determined and what do they depend on? 

The way GMM works is using the existing result from K-means and figure out the probability that a point belongs to each of the clusters rendered by K-means. (*note, this is only one way to initialize it, and there are many other ways, but we are only going to show this way here*)

GMM is particularly good when a given point has probability of belonging to two or more clusters, because it assigns the probability of a point belonging to different clusters. For example, given weight of a dog, we can assign that this dog either belongs to terrier distribution, golden retriever or collie, that this weight indicates it is either a fat terrier (20%) or a thin golden retriever (20%) or a normal collie (60%).

The formulas can be found in [[CS506#GMM (Gaussian Mixture Model) GMM-Probability]]

### What does it mean to stack the models together 

Stacking models together is a way of doing ensemble models, and generally it means to train multiple models (might be on different things) and train a model on the output. Common techniques are as followings:

- *Bagging* (Random Forest)
- *Boosting* (XGBoost, AdaBoost, LightGBM)
- *Voting* (hard/soft voting)
- *Averaging* (mean of predictions)
- *Stacking* (meta‑model on top of models)

### What does it mean to be linear in $\beta$ 

It is simply a change of variable to do the linear regression on $\beta$ instead of $x$. 

Instead of assigning a constant to $x$, we might want the model to learn the property of that line, thus we make the model learn and predict the parameter of $\beta_{1},\beta_{2},etc$. 

On the other hand, there's closed form formula for $\hat{\beta}$, which is $\hat{\beta} = (X^TX)^{-1}X^T y$, thus we can find the parameter of beta, to make a linear regression between x and y. 

### What is it i.i.d $N(0,\sigma^2)$

It often describes a collection of distributions, means each are independent and identically distributed, and i.i.d $N(0,\sigma^{2})$ means each is a normal distribution.
 
### Residuals vs fitted 

For a regression model:
$$
\begin{gathered}
y_{i} = \hat{y}_{i} + e_{i}
\end{gathered}
$$
, where,

*Fitted value* $\hat{y}_{i}$ is the model's prediction for observation $i$,
*Residual value* $e_{i} = y_{i}-\hat{y}_{i}$ is the unexplained part of $i$.

### TSS, RSS, ESS 

TSS = total variation in the data 
-> *“How much does the data vary overall?”*

ESS = variation explained by the model  
-> *“How much of that variation is captured by the model?”*

RSS = variation left unexplained (residuals) 
-> *“How much variation is left unexplained?”*

and they satisfy: $TSS = ESS + RSS$

each of them is calculated by the following formulas:

$$
\begin{gathered}
TSS = \sum\limits_{i=1}^{n}(y_{i} - \bar{y})^{2}\\
ESS = \sum\limits_{i=1}^{n}(\hat{y}_{i} - \bar{y})^{2}\\
RSS = \sum\limits_{i=1}^{n}(\hat{y}_{i} - y_{i})^{2}
\end{gathered}
$$

# Review Queue

## CS237

- [x] Expectation
- [x] Review the HW07 programming part
- [x] Review the HW08 problem 4b
- [x] Lab08 review
- [x] *Lab10 review all*
- [x] Review Anki
- [x] Finish the note on variance and Bernoulli distribution
- [x] understand Bernoulli and Binomial, take notes
- [x] Law of Total Variance
- [x] Quiz 3 Q4
- [ ] Reservoir sampling **await**[[Math Q#How does reservoir sampling work? *cont* | Reservoir Sampling]]
- [x] naive Bayes'
- [x] review HW09 Proving part (reservoir sampling)
- [x] Take notes on memoryless property, and the variance
- [x] poisson
- [x] exponential
- [x] derive exponential from geometric
- [x] derive poisson from binomial
- [x] review latest lab
- [x] HW9 Q3 proving
- [x] Anki for quiz4
- [x] HW12
---
## CS330

- [x] Master theorem
- [x] HW09 written portion
- [ ] Karatsuba **await** [[CS QUES#*DP* How does Karatsuba's algorithm work? *cont*| Karatsuba]]
- [ ] Strassen **await** [[CS QUES#*DP* How does Strassen's algorithm work? *cont*| Strassen]]
- [x] Dynamic programming
- [x] HW09 programming portion
- [x] Lab10, Q2
- [x] add explanation to masters theorem"leaf/root dominates the total work"
- [x] bellman ford
- [x] HW11
- [x] add notes for MST algorithms
- [x] lab12 proof
- [x] runtime of FF
- [x] flow value lemma 
- [x] add notes to all algorithms covered in class
- [x] *HW12 Q2*
- [x] review find_augmenting_path()
- [x] argue about HW11 Q1
- [x] meaning of backward edge and how do they map to cancel flow in real graph
- [x] homework 13
- [x] *midterm1*
- [x] *midterm2*
- [x] image segmentation
- [x] reversed graphs
- [x] how to verify a correct max flow
- [x] reduction
---
## CS391

- [x] *Midterm review*
- [x] *create Mongo DB account*
- [x] *create Upstash account*
- [x] why useSWR()
- [x] SSR, CSR, ISR
- [x] notes on SSR, CSR, ISR, SSG
- [x] API conventions
- [x] Next.js
- [x] RouteProvider
- [x] dis09
- [x] upstash and caching mechanism
- [x] course slides
- [x] page rendered in layout
- [x] *midterm1, and midterm2*
- [x] the mechanisms for page.tsx and layout.tsx
- [x] exclusive react native hooks
- [x] DAO 
- [x] ROM
- [x] COR
- [x] Singleton
- [x] useNavigate()
- [x] add notes to Memo() and useMemo()
- [x] route masking
- [x] `state` in Oauth
- [x] react Native rendering mechanism
- [x] more notes on cookies
- [x] onChange(()=>{})
- [x] fetching data
- [x] async and await
---
## CS460

- [x] *Midterm1*
- [x] *Midterm2*
- [x] *Primary copy locking*
- [x] Time stamp and Thomas write rule
- [x] flwor expression
- [x] Multiversion DBMS
- [x] Intuition of read and write rules in single version DB with commit bits
- [x] paste the note from piazza
- [x] take notes of multiversion read and write rule *check*
- [x] fully distributed locking
- [x] write rules for locking for DDBMS 
- [x] understand mapper and reducer
- [x] PS3
- [x] syntax in flwor
- [x] PS4 Q3 
- [x] undo-redo process
- [x] take notes on different LSNs
- [x] take notes on three types of loggings
- [x] redo-only pinnning mechanism
- [x] undo only forcing to disk
- [x] 2PC (two phase commit)
- [x] check pointing
---
## CS506

- [x] *Midterm1 review* 
- [x] KNN
- [x] GMM, MLE
- [x] GINI
- [x] LSA
- [x] Naive bayes
- [x] Support vector machine, Linear SVM
- [x] Width of SVM
- [x] how to find Vector $\vec{w}$ in SVM
- [x] Transformation on variable x to obtain the linear regression
- [x] linear regression, from the probabilistic perspective
- [x] *Review the linear regression hypothesis*
- [x] worksheets
- [x] use pandas in group project
- [x] logistic regression
- [x] stochastic gradient descent
- [x] tanh
- [x] gelu