# 🏆 Mathematics Olympiad — Class 12 Comprehensive Master Guide

> The most detailed reference for Class 12 Math Olympiad preparation covering complete syllabus, deep theory, all formulas, worked examples, problem-solving strategies, and proof techniques for RMO / INMO / IMO / USAMO / Putnam pathways.

---

## 📚 Table of Contents

1. [Olympiad Overview & Examination Pattern](#1-olympiad-overview--examination-pattern)
2. [Mathematical Logic & Proof Techniques](#2-mathematical-logic--proof-techniques)
3. [Algebra — Deep Theory & Formulas](#3-algebra--deep-theory--formulas)
4. [Number Theory — Complete Reference](#4-number-theory--complete-reference)
5. [Combinatorics — Full Theory & Formulas](#5-combinatorics--full-theory--formulas)
6. [Euclidean Geometry — Comprehensive](#6-euclidean-geometry--comprehensive)
7. [Inequalities — Complete Toolkit](#7-inequalities--complete-toolkit)
8. [Functions & Functional Equations](#8-functions--functional-equations)
9. [Polynomials — Deep Dive](#9-polynomials--deep-dive)
10. [Sequences & Series](#10-sequences--series)
11. [Trigonometry — Olympiad Level](#11-trigonometry--olympiad-level)
12. [Complex Numbers in Olympiads](#12-complex-numbers-in-olympiads)
13. [Graph Theory & Combinatorial Geometry](#13-graph-theory--combinatorial-geometry)
14. [Probability (Olympiad Context)](#14-probability-olympiad-context)
15. [Advanced Topics & Techniques](#15-advanced-topics--techniques)
16. [Classic Olympiad Problem Types](#16-classic-olympiad-problem-types)
17. [Problem-Solving Strategies](#17-problem-solving-strategies)
18. [Common Mistakes & Pitfalls](#18-common-mistakes--pitfalls)
19. [Topic-Wise Practice Problems](#19-topic-wise-practice-problems)
20. [Recommended Resources & Study Plan](#20-recommended-resources--study-plan)

---

## 1. Olympiad Overview & Examination Pattern

### 1.1 Indian Olympiad Pathway

```
School Level
     ↓
IOQM (Indian Olympiad Qualifier in Mathematics)
     ↓
RMO  (Regional Mathematical Olympiad)
     ↓
INMO (Indian National Mathematical Olympiad)
     ↓
IMOTC (IMO Training Camp)
     ↓
IMO  (International Mathematical Olympiad)
```

### 1.2 Examination Details

| Exam | Duration | Questions | Marks | Nature |
|------|----------|-----------|-------|--------|
| IOQM | 3 hours | 30 MCQ/Integer | 100 | Objective |
| RMO | 3 hours | 6 problems | — | Subjective proof |
| INMO | 4 hours | 6 problems | — | Subjective proof |
| IMO | 4.5 hrs × 2 days | 3+3 problems | 42 | Subjective proof |

### 1.3 International Competitions

| Competition | Country | Style |
|-------------|---------|-------|
| IMO | International | 6 proof problems |
| USAMO | USA | 6 proof problems |
| Putnam | USA (undergrad) | 12 problems, A+B sections |
| BMO | Balkans | 4 proof problems |
| APMO | Asia-Pacific | 5 proof problems |
| Shortlist | Pre-IMO | 30+ problems across topics |

### 1.4 Topic Distribution (Approximate)

```
Algebra         : ~25%
Number Theory   : ~25%
Combinatorics   : ~25%
Geometry        : ~25%

Subtopics frequently tested:
- Inequalities (within Algebra)
- Diophantine Equations (within Number Theory)
- Combinatorial Arguments (within Combinatorics)
- Circle Geometry & Concyclicity (within Geometry)
```

### 1.5 Scoring Philosophy

- Partial credit is possible in most olympiads (out of 7 per problem in IMO)
- A clean, complete proof of fewer problems beats incomplete attempts at many
- Clarity, rigor, and logical flow matter as much as the answer

---

## 2. Mathematical Logic & Proof Techniques

### 2.1 Logical Foundations

#### Statements and Connectives

```
Negation:      ¬P         (NOT P)
Conjunction:   P ∧ Q      (P AND Q)
Disjunction:   P ∨ Q      (P OR Q)
Implication:   P ⟹ Q     (If P then Q)
Biconditional: P ⟺ Q     (P if and only if Q)
```

#### Logical Equivalences

```
Contrapositive:  (P ⟹ Q) ≡ (¬Q ⟹ ¬P)
De Morgan:       ¬(P ∧ Q) ≡ ¬P ∨ ¬Q
                 ¬(P ∨ Q) ≡ ¬P ∧ ¬Q
Double Negation: ¬(¬P) ≡ P
```

### 2.2 Types of Proof

#### Direct Proof
Assume the hypothesis, apply definitions and theorems, arrive at conclusion.

```
Example: Prove that if n is odd, then n² is odd.
Proof: Let n = 2k+1. Then n² = (2k+1)² = 4k²+4k+1 = 2(2k²+2k)+1, which is odd. □
```

#### Proof by Contradiction
Assume the negation of what you want to prove, derive a contradiction.

```
Example: Prove √2 is irrational.
Assume √2 = p/q in lowest terms. Then 2q² = p², so p² is even, p is even.
Write p = 2m. Then 2q² = 4m², q² = 2m², so q is even. Contradiction (gcd(p,q)=1). □
```

#### Proof by Contrapositive
Instead of proving P ⟹ Q, prove ¬Q ⟹ ¬P.

```
Example: Prove that if n² is even, then n is even.
Contrapositive: If n is odd, n² is odd. (Shown in direct proof above.) □
```

#### Mathematical Induction

**Weak Induction:**
```
Step 1 (Base): Prove P(n₀) is true.
Step 2 (Inductive): Assume P(k) true, prove P(k+1).
Conclusion: P(n) is true for all n ≥ n₀.
```

**Strong Induction:**
```
Step 1 (Base): Prove P(n₀).
Step 2: Assume P(n₀), P(n₀+1), …, P(k) all true, prove P(k+1).
```

**Well-Ordering Principle:**
```
Every non-empty subset of ℕ has a least element.
(Equivalent to induction; useful for minimal counterexample arguments.)
```

#### Proof by Construction / Existence
Explicitly build an object satisfying the required properties.

#### Pigeonhole Proof
Show n+1 objects in n categories implies some category has ≥ 2 objects.

#### Extremal Principle
Consider the maximum or minimum element among those with a given property.

#### Invariant Method
Find a quantity that does not change (or only changes in one direction) under allowed operations.

---

## 3. Algebra — Deep Theory & Formulas

### 3.1 Fundamental Algebraic Identities

#### Basic Identities

```
(a + b)²    = a² + 2ab + b²
(a − b)²    = a² − 2ab + b²
(a + b)(a−b)= a² − b²

(a + b)³    = a³ + 3a²b + 3ab² + b³
(a − b)³    = a³ − 3a²b + 3ab² − b³

a³ + b³ = (a + b)(a² − ab + b²)
a³ − b³ = (a − b)(a² + ab + b²)

a⁴ − b⁴ = (a−b)(a+b)(a²+b²)
aⁿ − bⁿ = (a−b)(aⁿ⁻¹ + aⁿ⁻²b + … + bⁿ⁻¹)   for all n ≥ 1
aⁿ + bⁿ = (a+b)(aⁿ⁻¹ − aⁿ⁻²b + … + bⁿ⁻¹)   for odd n
```

#### Three-Variable Identities

```
(a+b+c)² = a²+b²+c² + 2(ab+bc+ca)

(a+b+c)³ = a³+b³+c³ + 3(a+b)(b+c)(c+a)

a³+b³+c³ − 3abc = (a+b+c)(a²+b²+c²−ab−bc−ca)
                 = ½(a+b+c)[(a−b)²+(b−c)²+(c−a)²]

If a+b+c = 0, then a³+b³+c³ = 3abc

a²+b²+c²−ab−bc−ca = ½[(a−b)²+(b−c)²+(c−a)²] ≥ 0

(ab+bc+ca)² = a²b²+b²c²+c²a² + 2abc(a+b+c)

a⁴+b⁴+c⁴ = (a²+b²+c²)² − 2(a²b²+b²c²+c²a²)
```

#### Sophie Germain Identity

```
a⁴ + 4b⁴ = (a²+2b²+2ab)(a²+2b²−2ab)
           = (a²+2ab+2b²)(a²−2ab+2b²)
```

#### Lagrange Identity

```
(a₁²+a₂²+…+aₙ²)(b₁²+b₂²+…+bₙ²) − (a₁b₁+a₂b₂+…+aₙbₙ)²
  = Σᵢ<ⱼ (aᵢbⱼ − aⱼbᵢ)²
```

### 3.2 Symmetric Polynomials

Let x₁, x₂, …, xₙ be variables. Define:

```
Elementary Symmetric Polynomials:
  e₁ = Σxᵢ
  e₂ = Σᵢ<ⱼ xᵢxⱼ
  e₃ = Σᵢ<ⱼ<ₖ xᵢxⱼxₖ
  ⋮
  eₙ = x₁x₂…xₙ

Power Sum Symmetric Polynomials:
  pₖ = Σxᵢᵏ  (k = 1, 2, 3, …)

Complete Homogeneous Symmetric Polynomials:
  hₖ = Σᵢ₁≤ᵢ₂≤…≤ᵢₖ xᵢ₁xᵢ₂…xᵢₖ
```

### 3.3 Vieta's Formulas

For polynomial P(x) = xⁿ + a₁xⁿ⁻¹ + a₂xⁿ⁻² + … + aₙ with roots r₁, r₂, …, rₙ:

```
e₁ = r₁+r₂+…+rₙ              = −a₁
e₂ = Σᵢ<ⱼ rᵢrⱼ               = +a₂
e₃ = Σᵢ<ⱼ<ₖ rᵢrⱼrₖ           = −a₃
⋮
eₙ = r₁r₂…rₙ                  = (−1)ⁿ aₙ
```

**For quadratic** ax² + bx + c = 0 with roots α, β:
```
α + β = −b/a
αβ   = c/a
α − β = √(b²−4ac)/a
```

**For cubic** ax³ + bx² + cx + d = 0 with roots α, β, γ:
```
α+β+γ        = −b/a
αβ+βγ+γα    = c/a
αβγ          = −d/a
α²+β²+γ²    = (α+β+γ)² − 2(αβ+βγ+γα)
α³+β³+γ³    = (α+β+γ)³ − 3(α+β+γ)(αβ+βγ+γα) + 3αβγ
```

### 3.4 Newton's Identities

Relating power sums pₖ to elementary symmetric polynomials eₖ:

```
p₁ − e₁ = 0
p₂ − e₁p₁ + 2e₂ = 0
p₃ − e₁p₂ + e₂p₁ − 3e₃ = 0
p₄ − e₁p₃ + e₂p₂ − e₃p₁ + 4e₄ = 0

General (k ≤ n):
  pₖ − e₁pₖ₋₁ + e₂pₖ₋₂ − … + (−1)ᵏ⁻¹eₖ₋₁p₁ + (−1)ᵏ k·eₖ = 0

For k > n:
  pₖ − e₁pₖ₋₁ + e₂pₖ₋₂ − … + (−1)ⁿ eₙpₖ₋ₙ = 0
```

**Application Example:**
If α+β+γ = 1, αβ+βγ+γα = 2, αβγ = 3, find α²+β²+γ²:
```
p₂ = e₁p₁ − 2e₂ = (1)(1) − 2(2) = 1 − 4 = −3
```

### 3.5 Binomial Theorem & Extensions

```
(a+b)ⁿ = Σₖ₌₀ⁿ C(n,k) aᵏ bⁿ⁻ᵏ

(1+x)ⁿ = Σₖ₌₀ⁿ C(n,k) xᵏ

Multinomial Theorem:
(x₁+x₂+…+xₘ)ⁿ = Σ [n!/(k₁!k₂!…kₘ!)] x₁ᵏ¹x₂ᵏ²…xₘᵏᵐ
  where k₁+k₂+…+kₘ = n
```

**Key Special Values:**
```
Σₖ₌₀ⁿ C(n,k) = 2ⁿ                    (x=1)
Σₖ₌₀ⁿ (−1)ᵏ C(n,k) = 0              (x=−1)
Σₖ₌₀ⁿ C(n,k)/2ⁿ = 1                 (probability sum)
Σₖ₌₀ⁿ k·C(n,k) = n·2ⁿ⁻¹             (differentiate)
Σₖ₌₀ⁿ k²·C(n,k) = n(n+1)·2ⁿ⁻²
Σₖ₌₀ⁿ C(n,k)² = C(2n,n)             (Vandermonde with m=n=r)
```

### 3.6 Quadratic Theory

**Discriminant Analysis:**
```
For ax² + bx + c = 0,   Δ = b² − 4ac

Δ > 0:  Two distinct real roots
Δ = 0:  One repeated real root
Δ < 0:  Two complex conjugate roots
```

**Quadratic with Integer Roots:**
```
For monic x² + bx + c, integer roots r,s satisfy:
  r + s = −b  (sum)
  rs = c      (product)
  → Factor: find two numbers with given sum and product
```

**Location of Roots:**
```
Both roots > 0  ⟺  b/a < 0  and  c/a > 0  and  Δ ≥ 0
Both roots < 0  ⟺  b/a > 0  and  c/a > 0  and  Δ ≥ 0
Roots of opposite sign ⟺ c/a < 0
```

### 3.7 Systems of Equations

**Symmetric Systems:**
For systems in x, y where equations are symmetric, substitute:
```
s = x + y,   p = xy
Then x,y are roots of t² − st + p = 0.
```

**Homogeneous Systems:**
Divide by highest power variable, substitute t = y/x.

**SOS (Sum of Squares) Technique:**
```
Express as sum of squares = 0 to find when equality holds.
Example: a²+b²+c² = ab+bc+ca
⟺ 2a²+2b²+2c² − 2ab−2bc−2ca = 0
⟺ (a−b)²+(b−c)²+(c−a)² = 0
⟹ a = b = c
```

---

## 4. Number Theory — Complete Reference

### 4.1 Divisibility Theory

#### Basic Definitions

```
a | b  means a divides b, i.e. b = ka for some integer k

Properties:
  a|b and b|c  ⟹  a|c         (transitivity)
  a|b and a|c  ⟹  a|(bx+cy)   (linear combinations)
  a|b and b|a  ⟹  a = ±b      (antisymmetry)
  a|b  ⟹  a|bc                 (any multiple)
  a|b  ⟹  ac|bc                (scaling)
```

#### Euclid's Division Lemma

```
For any integers a, b with b > 0:
∃ unique integers q, r such that:
    a = bq + r,   0 ≤ r < b

q = quotient,  r = remainder
```

### 4.2 GCD and LCM

```
gcd(a,b) = largest positive integer dividing both a and b
lcm(a,b) = smallest positive integer divisible by both

Key Properties:
  gcd(a,b) = gcd(b, a mod b)          [Euclidean algorithm]
  gcd(a,b) · lcm(a,b) = |ab|
  gcd(a,b) = gcd(a, b+ka) for any k
  gcd(a+b, a−b) | 2gcd(a,b)
  gcd(aⁿ, bⁿ) = gcd(a,b)ⁿ
  gcd(a,bc) = gcd(a,b)·gcd(a,c)  if gcd(a,b) = 1... [NOT always true]

Bezout's Identity:
  gcd(a,b) = ax + by  for some integers x, y (not unique)
  ∃ solution to ax + by = c  ⟺  gcd(a,b) | c
```

#### Extended Euclidean Algorithm

```
To find x,y such that ax + by = gcd(a,b):
Back-substitute from the Euclidean algorithm steps.

Example: gcd(35, 13)
  35 = 2·13 + 9
  13 = 1·9  + 4
   9 = 2·4  + 1
   4 = 4·1  + 0   → gcd = 1

Back-substitute:
  1 = 9 − 2·4
    = 9 − 2·(13−9) = 3·9 − 2·13
    = 3·(35−2·13) − 2·13 = 3·35 − 8·13
So x = 3, y = −8:  3·35 − 8·13 = 1 ✓
```

### 4.3 Prime Numbers

#### Fundamental Theorem of Arithmetic

```
Every integer n > 1 can be written uniquely as:
    n = p₁^a₁ · p₂^a₂ · … · pₖ^aₖ
where p₁ < p₂ < … < pₖ are primes and aᵢ ≥ 1.
```

#### Prime Testing

```
To test if n is prime, check divisibility by all primes p ≤ √n.
(If n has a factor, it has one ≤ √n.)

There are infinitely many primes. (Euclid's proof by contradiction.)
```

#### Prime Counting & Distribution

```
π(x) = number of primes ≤ x

Prime Number Theorem (not proved here, but useful):
    π(x) ~ x/ln(x)  as x → ∞

Bertrand's Postulate:
    For every n ≥ 1, there exists a prime p with n < p ≤ 2n.
```

#### Types of Primes

```
Twin primes:     (p, p+2) both prime — e.g. (11,13), (17,19)
Mersenne primes: Mₙ = 2ⁿ−1 prime — requires n prime (necessary, not sufficient)
Fermat primes:   Fₙ = 2^(2ⁿ)+1 — e.g. 3, 5, 17, 257, 65537
Safe primes:     p prime and (p−1)/2 also prime
```

### 4.4 Modular Arithmetic

#### Congruence Properties

```
a ≡ b (mod m)  iff  m | (a−b)

Reflexivity:    a ≡ a (mod m)
Symmetry:       a ≡ b ⟹ b ≡ a
Transitivity:   a ≡ b, b ≡ c ⟹ a ≡ c
Addition:       a ≡ b, c ≡ d ⟹ a+c ≡ b+d (mod m)
Multiplication: a ≡ b, c ≡ d ⟹ ac ≡ bd (mod m)
Power:          a ≡ b ⟹ aⁿ ≡ bⁿ (mod m)
Division:       ac ≡ bc (mod m)  ⟹  a ≡ b (mod m/gcd(c,m))
```

#### Cancellation Law

```
ac ≡ bc (mod m)  and  gcd(c,m) = 1  ⟹  a ≡ b (mod m)
```

#### Residue Classes

```
Zₘ = {0, 1, 2, …, m−1}  (complete residue system mod m)
Zₘ* = {a : 1 ≤ a ≤ m, gcd(a,m) = 1}  (reduced residue system)
|Zₘ*| = φ(m)
```

### 4.5 Key Number Theory Theorems

#### Fermat's Little Theorem

```
If p is prime and p ∤ a:
    aᵖ⁻¹ ≡ 1 (mod p)
Equivalently:
    aᵖ ≡ a (mod p)  for ALL a

Use: Computing large powers mod prime p
  e.g. 2¹⁰⁰ mod 7: 2⁶ ≡ 1 (mod 7), 100 = 16·6+4, so 2¹⁰⁰ = (2⁶)¹⁶·2⁴ ≡ 1·16 ≡ 2 (mod 7)
```

#### Euler's Theorem

```
If gcd(a, n) = 1:
    a^φ(n) ≡ 1 (mod n)

(Generalizes Fermat: when n = p prime, φ(p) = p−1)
```

#### Euler's Totient Function

```
φ(n) = |{k : 1 ≤ k ≤ n, gcd(k,n) = 1}|

Formulas:
  φ(1) = 1
  φ(p) = p−1                  for prime p
  φ(pᵏ) = pᵏ − pᵏ⁻¹ = pᵏ⁻¹(p−1)
  φ(mn) = φ(m)φ(n)           if gcd(m,n) = 1
  φ(n) = n · Π(1 − 1/p)      [product over distinct prime divisors p of n]

Sum formula:
  Σ_{d|n} φ(d) = n

Examples:
  φ(12) = 12·(1−1/2)·(1−1/3) = 12·1/2·2/3 = 4
  φ(30) = 30·(1−1/2)·(1−1/3)·(1−1/5) = 8
```

#### Wilson's Theorem

```
p is prime  ⟺  (p−1)! ≡ −1 (mod p)

Converse: If (n−1)! ≡ −1 (mod n), then n is prime.

Application: Finding solutions to x² ≡ −1 (mod p)
  If p ≡ 1 (mod 4), x = ((p−1)/2)! works.
```

#### Chinese Remainder Theorem (CRT)

```
System:
  x ≡ a₁ (mod n₁)
  x ≡ a₂ (mod n₂)
  ⋮
  x ≡ aₖ (mod nₖ)

Condition: gcd(nᵢ, nⱼ) = 1 for all i ≠ j

Then: Unique solution mod N = n₁n₂…nₖ

Construction:
  Nᵢ = N/nᵢ
  Mᵢ = Nᵢ⁻¹ (mod nᵢ)   [modular inverse]
  x = Σ aᵢNᵢMᵢ (mod N)
```

### 4.6 Arithmetic Functions & Multiplicativity

```
f(n) is multiplicative if f(mn) = f(m)f(n) whenever gcd(m,n) = 1.

Key multiplicative functions:
  φ(n)  — Euler's totient
  τ(n)  — number of divisors
  σ(n)  — sum of divisors
  σₖ(n) — sum of k-th powers of divisors
  μ(n)  — Möbius function
  λ(n)  — Liouville function
```

#### Number of Divisors

```
If n = p₁^a₁ · p₂^a₂ · … · pₖ^aₖ:
  τ(n) = (a₁+1)(a₂+1)…(aₖ+1)

Examples:
  τ(12) = τ(2²·3) = 3·2 = 6    → divisors: 1,2,3,4,6,12
  τ(p) = 2 for any prime p
  τ(n) is odd iff n is a perfect square
```

#### Sum of Divisors

```
σ(n) = Σ_{d|n} d = Π (pᵢ^(aᵢ+1) − 1)/(pᵢ − 1)

n is perfect  if σ(n) = 2n
n is abundant if σ(n) > 2n
n is deficient if σ(n) < 2n
```

#### Möbius Function

```
μ(1) = 1
μ(n) = (−1)ᵏ  if n = p₁p₂…pₖ  (distinct primes)
μ(n) = 0       if p² | n for some prime p

Möbius Inversion:
  If g(n) = Σ_{d|n} f(d), then f(n) = Σ_{d|n} μ(n/d) g(d)
```

### 4.7 Diophantine Equations

#### Linear Diophantine Equations

```
ax + by = c  has integer solutions  ⟺  gcd(a,b) | c

If (x₀, y₀) is one solution:
  General solution: x = x₀ + (b/d)t,  y = y₀ − (a/d)t
  where d = gcd(a,b), t ∈ ℤ
```

#### Pythagorean Triples

```
All primitive Pythagorean triples (gcd(a,b,c)=1, a²+b²=c²):
  a = m²−n², b = 2mn, c = m²+n²
  where m > n > 0, gcd(m,n)=1, m−n odd

General triple: multiply any primitive triple by any positive integer k.

Examples: (3,4,5), (5,12,13), (8,15,17), (7,24,25), (20,21,29)
```

#### Pell's Equation

```
x² − Dy² = 1  (D not a perfect square)

Always has infinitely many solutions.
Fundamental solution (x₁, y₁) found via continued fractions of √D.
Subsequent solutions: xₙ+yₙ√D = (x₁+y₁√D)ⁿ
```

#### Fermat's Last Theorem

```
xⁿ + yⁿ = zⁿ  has no positive integer solutions for n ≥ 3.
(Proved by Andrew Wiles, 1995 — not required to prove in olympiad!)
```

### 4.8 Lifting the Exponent Lemma (LTE)

For odd prime p with p | a−b, p ∤ a, p ∤ b:

```
vₚ(aⁿ − bⁿ) = vₚ(a−b) + vₚ(n)
vₚ(aⁿ + bⁿ) = vₚ(a+b) + vₚ(n)   [only when n is odd]
```

For p = 2, 2 | a−b (so a,b both odd):

```
v₂(aⁿ − bⁿ) = v₂(a−b) + v₂(a+b) + v₂(n) − 1
```

where vₚ(n) = largest k such that pᵏ | n.

### 4.9 Legendre's Formula

```
vₚ(n!) = Σ_{k=1}^{∞} ⌊n/pᵏ⌋ = (n − Sₚ(n))/(p−1)

where Sₚ(n) = sum of digits of n in base p.

Number of trailing zeros of n! = v₅(n!) = Σ⌊n/5ᵏ⌋
```

### 4.10 Quadratic Residues

```
a is a quadratic residue (QR) mod p if x² ≡ a (mod p) has a solution.

Euler's Criterion:
  a^((p−1)/2) ≡ 1 (mod p)   if a is a QR
  a^((p−1)/2) ≡ −1 (mod p)  if a is a NQR

Legendre Symbol: (a/p) = a^((p−1)/2) mod p ∈ {−1, 0, 1}

Law of Quadratic Reciprocity:
  (p/q)(q/p) = (−1)^((p−1)/2 · (q−1)/2)  for odd primes p≠q

Supplemental:
  (−1/p) = (−1)^((p−1)/2)  → −1 is QR mod p iff p ≡ 1 (mod 4)
  (2/p) = (−1)^((p²−1)/8)  → 2 is QR mod p iff p ≡ ±1 (mod 8)
```

---

## 5. Combinatorics — Full Theory & Formulas

### 5.1 Counting Principles

#### Rule of Sum (Addition Principle)

```
If event A can occur in m ways and event B in n ways,
and A, B are mutually exclusive:
    Total = m + n
```

#### Rule of Product (Multiplication Principle)

```
If a task has two stages: m ways then n ways:
    Total = m × n
```

#### Complementary Counting

```
|A| = |Universal Set| − |Aᶜ|

Often easier to count what we DON'T want.
```

### 5.2 Permutations & Combinations

```
Arrangements of n distinct objects: n!

P(n,r) = n!/(n−r)!  [r-permutations of n objects]

C(n,r) = n!/(r!(n−r)!)  [r-combinations, "n choose r"]

With repetition allowed:
  Arrangements: nʳ
  Combinations: C(n+r−1, r)

Multinomial coefficient: n!/(n₁!n₂!…nₖ!)
  where n₁+n₂+…+nₖ = n

Circular permutations: (n−1)!
Necklace (up to reflection): (n−1)!/2
```

### 5.3 Binomial Coefficients

#### Pascal's Triangle Properties

```
C(n,0) = C(n,n) = 1
C(n,k) = C(n,n−k)           [symmetry]
C(n,k) = C(n−1,k−1)+C(n−1,k)  [Pascal's rule]
C(n,k) = (n/k)·C(n−1,k−1)
```

#### Key Identities

```
Σₖ₌₀ⁿ C(n,k) = 2ⁿ                    [all subsets]
Σₖ₌₀ⁿ C(n,k)² = C(2n,n)              [Vandermonde k=n]
Σₖ₌₀ⁿ (−1)ᵏC(n,k) = 0               [signed sum]
Σₖ₌₀⌊n/2⌋ C(n,2k) = 2ⁿ⁻¹            [even terms]
C(r,r)+C(r+1,r)+…+C(n,r) = C(n+1,r+1)  [hockey stick]
Σₖ C(m,k)C(n,r−k) = C(m+n,r)         [Vandermonde]
```

### 5.4 Inclusion-Exclusion Principle

```
|A₁ ∪ A₂ ∪ … ∪ Aₙ|
  = Σ|Aᵢ| − Σᵢ<ⱼ|Aᵢ∩Aⱼ| + Σᵢ<ⱼ<ₖ|Aᵢ∩Aⱼ∩Aₖ| − … + (−1)ⁿ⁺¹|A₁∩…∩Aₙ|

Two sets:  |A∪B| = |A| + |B| − |A∩B|
Three sets: |A∪B∪C| = |A|+|B|+|C| − |A∩B|−|A∩C|−|B∩C| + |A∩B∩C|
```

**Applications:**
- Counting integers in [1,n] NOT divisible by any of p₁,…,pₖ
- Derangements (count via IE)
- Surjective functions (onto functions)

### 5.5 Derangements

```
D(n) = n! · Σₖ₌₀ⁿ (−1)ᵏ/k!
     = n! · [1 − 1/1! + 1/2! − 1/3! + … + (−1)ⁿ/n!]
     ≈ n!/e  (for large n)

Recurrence:
  D(n) = (n−1)[D(n−1) + D(n−2)]
  D(n) = n·D(n−1) + (−1)ⁿ

Values: D(1)=0, D(2)=1, D(3)=2, D(4)=9, D(5)=44, D(6)=265

Probability of derangement ≈ 1/e ≈ 0.3679
```

### 5.6 Stirling Numbers

#### Stirling Numbers of the Second Kind S(n,k)

```
S(n,k) = number of ways to partition {1,…,n} into k non-empty subsets

Recurrence: S(n,k) = k·S(n−1,k) + S(n−1,k−1)
Boundary:   S(n,1) = 1,  S(n,n) = 1,  S(n,0) = [n=0]

Values:
  S(4,2) = 7
  S(5,2) = 15
  S(4,3) = 6
  S(5,3) = 25

Bell number Bₙ = Σₖ₌₀ⁿ S(n,k)  [total partitions of {1,…,n}]
B₀=1, B₁=1, B₂=2, B₃=5, B₄=15, B₅=52
```

#### Stirling Numbers of the First Kind s(n,k)

```
s(n,k) = number of permutations of n with exactly k cycles

x(x−1)(x−2)…(x−n+1) = Σₖ s(n,k) xᵏ
```

### 5.7 Catalan Numbers

```
Cₙ = C(2n,n)/(n+1) = C(2n,n) − C(2n,n+1)

Recurrence: Cₙ = Σₖ₌₀ⁿ⁻¹ CₖCₙ₋₁₋ₖ = (2(2n−1)/(n+1))·Cₙ₋₁

C₀=1, C₁=1, C₂=2, C₃=5, C₄=14, C₅=42, C₆=132

Catalan numbers count:
  1. Valid strings of n pairs of balanced parentheses
  2. Full binary trees with n+1 leaves
  3. Triangulations of convex (n+2)-gon
  4. Monotonic lattice paths from (0,0) to (n,n) not crossing diagonal
  5. Sequences 1,2,…,2n where no partial sum is negative
  6. Stack-sortable permutations of {1,…,n}
  7. Ways to connect 2n points on circle with n non-crossing chords
```

### 5.8 Pigeonhole Principle

#### Basic Form

```
If n+1 objects are distributed into n boxes,
at least one box contains ≥ 2 objects.
```

#### Generalized Form

```
If kn+1 objects into n boxes,
at least one box contains ≥ k+1 objects.

If N objects into n boxes, some box has ≥ ⌈N/n⌉ objects.
```

#### Applications

```
1. Among any 13 people, two share a birth month.
2. Among n+1 integers in {1,…,2n}, two are consecutive.
3. Among any 5 points in a unit square, two are within √2/2 of each other.
4. In any sequence of n²+1 distinct numbers, there exists an increasing or
   decreasing subsequence of length ≥ n+1. (Erdős–Szekeres)
```

### 5.9 Double Counting

Count the same quantity two ways to establish an identity.

```
Classic: Sum of degrees in a graph = 2 × number of edges
  (Each edge contributes 1 to each endpoint's degree)

Binomial identity via double counting:
  Σₖ k·C(n,k) = n·2ⁿ⁻¹
  LHS: Choose a committee of any size, designate one leader
  RHS: Choose the leader first (n ways), then choose rest (2ⁿ⁻¹ ways)
```

### 5.10 Generating Functions

```
Ordinary GF of sequence (aₙ):  f(x) = Σ aₙxⁿ
Exponential GF of sequence (aₙ):  f(x) = Σ (aₙ/n!)xⁿ

Common GFs:
  1/(1−x) = 1 + x + x² + x³ + …          (aₙ = 1)
  1/(1−x)² = Σ (n+1)xⁿ                   (aₙ = n+1)
  1/(1−x)ʳ = Σ C(n+r−1,r−1) xⁿ          (aₙ = C(n+r−1,r−1))
  eˣ = Σ xⁿ/n!                            (EGF of 1)
  (1+x)ⁿ = Σ C(n,k) xᵏ                   (Binomial GF)

Recurrence → GF: Substitute the recurrence, solve for f(x), extract [xⁿ].

Fibonacci:
  F(x) = x/(1−x−x²),  Fₙ = (φⁿ − ψⁿ)/√5
  where φ = (1+√5)/2, ψ = (1−√5)/2
```

### 5.11 Burnside's Lemma (Pólya Enumeration)

```
Number of distinct objects under group G of symmetries:
|X/G| = (1/|G|) · Σ_{g∈G} |Fix(g)|

where Fix(g) = set of objects fixed by symmetry g.

Example: Colorings of a square with k colors up to rotation:
  Rotations: e, r, r², r³  (by 0°, 90°, 180°, 270°)
  Fix(e) = k⁴, Fix(r) = k, Fix(r²) = k², Fix(r³) = k
  Distinct = (k⁴ + k + k² + k)/4 = (k⁴+k²+2k)/4
```

---

## 6. Euclidean Geometry — Comprehensive

### 6.1 Fundamental Theorems

#### Angle Facts

```
Angles on a straight line: sum = 180°
Angles at a point: sum = 360°
Vertically opposite angles are equal
Alternate interior angles (parallel lines): equal
Co-interior (same-side) angles: sum = 180°
Corresponding angles (parallel lines): equal
```

#### Triangle Angle Theorems

```
Sum of angles in triangle: ∠A + ∠B + ∠C = 180°
Exterior angle = sum of two non-adjacent interior angles
In an isosceles triangle, base angles are equal
Equilateral triangle: all angles = 60°
```

### 6.2 Triangle Formulas — Complete Set

#### Area Formulas

```
Δ = ½bh                              (base × height)
Δ = ½ab sin C                        (two sides, included angle)
Δ = √[s(s−a)(s−b)(s−c)]             (Heron's formula)
  where s = (a+b+c)/2

Δ = abc/(4R)                         (via circumradius R)
Δ = rs                               (via inradius r, semiperimeter s)
Δ = r_a(s−a) = r_b(s−b) = r_c(s−c)  (via excircle radii)
```

#### Sine Rule

```
a/sin A = b/sin B = c/sin C = 2R

Useful for: finding unknown sides/angles from partial info
            proving concyclicity (same circumradius)
```

#### Cosine Rule

```
a² = b² + c² − 2bc cos A
b² = a² + c² − 2ac cos B
c² = a² + b² − 2ab cos C

cos A = (b²+c²−a²)/(2bc)
```

#### Projection Formula

```
a = b cos C + c cos B
b = a cos C + c cos A
c = a cos B + b cos A
```

#### Half-Angle Formulas in Triangle

```
sin(A/2) = √[(s−b)(s−c)/(bc)]
cos(A/2) = √[s(s−a)/(bc)]
tan(A/2) = r/(s−a) = √[(s−b)(s−c)/(s(s−a))]

Also:
  sin A = 2·Δ/(bc)
  tan A = 2Δ/(b²+c²−a²)
```

#### Special Centers

```
Centroid G:   Intersection of medians; divides each median 2:1 from vertex
Circumcenter O: Intersection of perpendicular bisectors; equidistant from vertices
Incenter I:    Intersection of angle bisectors; equidistant from sides
Orthocenter H: Intersection of altitudes
Nine-Point Center N: Midpoint of OH

Euler Line: O, G, H are collinear. OG:GH = 1:2
Euler's Formula: OI² = R(R−2r)  [O=circumcenter, I=incenter]
Nine-point radius = R/2
```

#### Median Formulas

```
Median from A to midpoint M of BC:
  m_a² = (2b²+2c²−a²)/4 = b²/2 + c²/2 − a²/4

m_a² + m_b² + m_c² = (3/4)(a²+b²+c²)
```

#### Altitude Formulas

```
Altitude from A: h_a = 2Δ/a = b sin C = c sin B

h_a = 2bc sin A / (2a) = abc/(2Rbc) ... 
More directly: h_a · a = 2Δ  so  h_a = 2Δ/a
```

#### Angle Bisector Length

```
Length of bisector from A to D on BC:
  t_a = (2bc cos(A/2))/(b+c)
  t_a² = bc[(b+c)²−a²]/(b+c)²
```

### 6.3 Circle Geometry

#### Basic Circle Theorems

```
Angle at center = 2 × angle at circumference (same arc)
Angles in same segment are equal
Angle in semicircle = 90°
Sum of opposite angles in cyclic quadrilateral = 180°
Tangent-radius: perpendicular at point of tangency
Tangents from external point: equal length
Alternate segment theorem: angle between tangent and chord = angle in alternate segment
```

#### Chord and Power Theorems

```
Intersecting Chords:
  If chords AB and CD intersect at P inside circle:
    PA · PB = PC · PD

Secant-Secant (external point P):
    PA · PB = PC · PD

Tangent-Secant (external point P, tangent PT):
    PT² = PA · PB

Power of a Point:
  pow(P) = PA · PB  (signed: negative if P inside circle)
  pow(P) = PO² − r²  (O = center, r = radius)
```

#### Arc and Chord Relationships

```
Equal chords ↔ equal arcs ↔ equal central angles
Chord length = 2r sin(θ/2)  where θ = central angle
Arc length = rθ  (θ in radians)
```

### 6.4 Ceva's and Menelaus' Theorems

#### Ceva's Theorem

```
In triangle ABC, points D on BC, E on CA, F on AB.
Cevians AD, BE, CF are concurrent  ⟺

  (AF/FB) · (BD/DC) · (CE/EA) = 1

(All ratios positive when D,E,F are inside the segments)
```

**Special cases:**
```
Centroid:     D,E,F are midpoints → each ratio = 1 ✓
Incenter:     AF/FB = c/a, BD/DC = a/b, CE/EA = b/c → product = 1 ✓
Symmedian:    BD/DC = AB²/AC², etc.
```

#### Trigonometric Form of Ceva

```
AD, BE, CF concurrent  ⟺
  (sin∠BAD/sin∠DAC) · (sin∠CBE/sin∠EBA) · (sin∠ACF/sin∠FCB) = 1
```

#### Menelaus' Theorem

```
Points D on line BC, E on line CA, F on line AB (at least one external):
D, E, F collinear  ⟺

  (AF/FB) · (BD/DC) · (CE/EA) = −1  [signed ratios]
  or equivalently (using unsigned):
  (AF/FB) · (BD/DC) · (CE/EA) = 1   [but odd number of external points]
```

### 6.5 Ptolemy's Theorem

```
For cyclic quadrilateral ABCD (vertices in order on circle):
    AC · BD = AB · CD + AD · BC    [Ptolemy's Theorem]

Ptolemy's Inequality (for any quadrilateral):
    AC · BD ≤ AB · CD + AD · BC
Equality iff ABCD is cyclic (inscribed in a circle).
```

**Applications:**
```
For regular hexagon with side 1: diagonals have lengths 1, √3, 2.
For equilateral triangle inscribed in circle: Ptolemy gives useful identities.
```

### 6.6 Stewart's Theorem

```
In triangle ABC, with cevian AD (D on BC):
Let BD = m, DC = n, AD = d, AB = c, AC = b, BC = a = m+n.

    b²m + c²n = a(d² + mn)

Memory aid: "man + dad = bmb + cnc"... or just: b²m + c²n = a·d² + a·mn
```

### 6.7 Nine-Point Circle

```
The nine-point circle passes through:
  • Three midpoints of sides (M_A, M_B, M_C)
  • Three feet of altitudes (H_A, H_B, H_C)
  • Three midpoints of AH, BH, CH (where H = orthocenter)

Nine-point center N = midpoint of OH
Nine-point radius = R/2
Feuerbach's Theorem: Nine-point circle is internally tangent to incircle
                     and externally tangent to each excircle.
```

### 6.8 Radical Axis

```
For two circles with centers O₁, O₂ and radii r₁, r₂:
Radical axis = locus of points P with equal power w.r.t. both circles:
  PO₁² − r₁² = PO₂² − r₂²

This is a line perpendicular to O₁O₂.

Radical Center: For three circles, the three radical axes (pairwise) are concurrent.

If circles intersect, radical axis = common chord.
If circles are tangent, radical axis = common tangent at tangency point.
```

### 6.9 Harmonic Division & Cross-Ratio

```
Points A, B; C, D (in that order on line) form a harmonic range if:
  AC/CB = −AD/DB   (signed)   i.e.  AC/CB + AD/DB = 0

Equivalently: (A,B;C,D) = −1   [cross-ratio]

Harmonic conjugate: If (A,B;C,D) = −1, then C and D are harmonic conjugates
                    w.r.t. A and B.
```

### 6.10 Inversion

```
Inversion with center O and radius r:
  Point P maps to P* on ray OP such that OP · OP* = r²

Properties:
  • Circles not through O ↔ circles not through O
  • Circles through O ↔ lines not through O
  • Lines through O ↔ themselves
  • Angles preserved (conformal mapping)
  • Distances: P*Q* = r² · PQ / (OP · OQ)

Use: Simplify tangency/intersection problems; convert circle problems to line problems.
```

### 6.11 Trigonometric Cevians — Angle Bisector Theorem

```
Angle bisector from A to D on BC:
  BD/DC = AB/AC = c/b

External bisector from A to D' on BC (extended):
  BD'/D'C = c/b   [but D' is external to BC]

D and D' are harmonic conjugates w.r.t. B and C.
```

---

## 7. Inequalities — Complete Toolkit

### 7.1 Basic Inequalities

```
For real x:   x² ≥ 0   with equality iff x = 0.
For positive reals: a/b + b/a ≥ 2   with equality iff a = b.
Triangle inequality: |a+b| ≤ |a| + |b|
Reverse triangle: ||a|−|b|| ≤ |a−b|
```

### 7.2 AM-GM Inequality

#### Two-Variable Form

```
(a+b)/2 ≥ √(ab)   for a,b ≥ 0

Equality iff a = b.
Proof: (√a − √b)² ≥ 0 ⟹ a+b ≥ 2√(ab).
```

#### n-Variable Form

```
(a₁+a₂+…+aₙ)/n ≥ (a₁a₂…aₙ)^(1/n)   for aᵢ ≥ 0

Equality iff a₁ = a₂ = … = aₙ.
```

#### Weighted AM-GM

```
For weights wᵢ ≥ 0 with Σwᵢ = 1:
  w₁a₁ + w₂a₂ + … + wₙaₙ ≥ a₁^w₁ · a₂^w₂ · … · aₙ^wₙ
```

#### AM-GM Tricks

```
To maximize/minimize a product with a fixed sum, use AM-GM:
  a+b+c = k (fixed) ⟹ abc ≤ (k/3)³   with equality at a=b=c=k/3

To prove xⁿ + yⁿ ≥ xⁿ⁻¹y + yⁿ⁻¹x:
  AM-GM on xⁿ, yⁿ:  (xⁿ+yⁿ)/2 ≥ xⁿ/²yⁿ/² ← not quite right approach.
  Better: factor as (xⁿ⁻¹−yⁿ⁻¹)(x−y) ≥ 0.
```

### 7.3 Cauchy-Schwarz Inequality

#### Standard Form

```
(Σaᵢ²)(Σbᵢ²) ≥ (Σaᵢbᵢ)²

Equality iff aᵢ/bᵢ is constant (vectors are proportional).
```

#### Engel Form (Sedrakyan / Titu's Lemma)

```
a₁²/b₁ + a₂²/b₂ + … + aₙ²/bₙ ≥ (a₁+a₂+…+aₙ)²/(b₁+b₂+…+bₙ)

(for bᵢ > 0)

Extremely useful in olympiads! Rewrite fractions as squares over denominator.
```

#### Cauchy-Schwarz for Sums

```
(Σaᵢbᵢ)² ≤ (Σaᵢ²)(Σbᵢ²)
(Σaᵢ/bᵢ)(Σaᵢbᵢ) ≥ (Σaᵢ)²
```

### 7.4 Power Mean Inequality

```
For positive reals a₁,…,aₙ:

M(r) = [(a₁ʳ+a₂ʳ+…+aₙʳ)/n]^(1/r)   (r ≠ 0)
M(0) = (a₁a₂…aₙ)^(1/n)   [geometric mean]
M(−∞) = min(aᵢ),  M(+∞) = max(aᵢ)

Chain:  min ≤ HM ≤ GM ≤ AM ≤ QM ≤ max

HM = n/(1/a₁+…+1/aₙ)   [Harmonic Mean]
GM = (a₁…aₙ)^(1/n)      [Geometric Mean]
AM = (a₁+…+aₙ)/n        [Arithmetic Mean]
QM = √[(a₁²+…+aₙ²)/n]  [Quadratic Mean / RMS]
```

### 7.5 Jensen's Inequality

```
f is convex on interval I: f''(x) ≥ 0, or equivalently
  f(λx+(1−λ)y) ≤ λf(x)+(1−λ)f(y)   for λ ∈ [0,1]

Jensen's Inequality (for convex f):
  f((x₁+…+xₙ)/n) ≤ (f(x₁)+…+f(xₙ))/n

Weighted Jensen:
  f(Σwᵢxᵢ) ≤ Σwᵢf(xᵢ)   [convex f, wᵢ ≥ 0, Σwᵢ = 1]

For concave f: inequalities reverse.

Convex functions: eˣ, xᵃ (a≥1 or a≤0), x², −ln x, x ln x
Concave functions: ln x, √x, xᵃ (0<a<1), sin x (on [0,π])
```

### 7.6 Chebyshev's Sum Inequality

```
If a₁ ≥ a₂ ≥ … ≥ aₙ and b₁ ≥ b₂ ≥ … ≥ bₙ (same order):
    n·(a₁b₁+a₂b₂+…+aₙbₙ) ≥ (a₁+a₂+…+aₙ)(b₁+b₂+…+bₙ)

If sequences are in opposite order (one increasing, one decreasing):
    n·Σaᵢbᵢ ≤ (Σaᵢ)(Σbᵢ)
```

### 7.7 Rearrangement Inequality

```
If a₁ ≤ a₂ ≤ … ≤ aₙ and b₁ ≤ b₂ ≤ … ≤ bₙ, then for any permutation σ:

  a₁b₁+a₂b₂+…+aₙbₙ ≥ a₁bσ(1)+…+aₙbσ(n) ≥ a₁bₙ+a₂bₙ₋₁+…+aₙb₁

(Maximum when sorted same order; minimum when sorted opposite order.)
```

### 7.8 Schur's Inequality

```
For non-negative a,b,c and t > 0:
  aᵗ(a−b)(a−c) + bᵗ(b−a)(b−c) + cᵗ(c−a)(c−b) ≥ 0

For t = 1:
  a³+b³+c³ + abc ≥ ab(a+b) + bc(b+c) + ca(c+a)
  Equivalently: p₃ − p₂·e₁ + p₁·e₂ − 3e₃ ≥ 0  [using symmetric polys]

For t = 2:
  a⁴+b⁴+c⁴ + abc(a+b+c) ≥ (a³b+b³c+c³a) + (ab³+bc³+ca³)
```

### 7.9 Muirhead's Inequality

```
Notation: [a,b,c] = (1/6) Σ_{sym} xᵃyᵇzᶜ  (symmetric sum over 6 permutations)

[a,b,c] majorizes [x,y,z] if:
  a ≥ x
  a+b ≥ x+y
  a+b+c = x+y+z

Muirhead: [a,b,c] majorizes [x,y,z]  ⟹  Σ_{sym} xᵃyᵇzᶜ ≥ Σ_{sym} xˣyʸzᶻ

Examples:
  [3,0,0] > [2,1,0] > [1,1,1]
  So: a³+b³+c³ ≥ a²b+ab²+b²c+bc²+c²a+ca² ÷ ... 
  i.e.: Σ a³ ≥ Σ a²b  (i.e. [3,0,0] ≥ [2,1,0])
  and:  Σ a²b ≥ 3abc   (i.e. [2,1,0] ≥ [1,1,1])

Note: Muirhead needs the inequality to be between symmetric sums.
For non-symmetric or with constraints, other tools are better.
```

### 7.10 SOS (Sum of Squares) Method

```
Express f(a,b,c) = Σ cᵢⱼ(aᵢ−aⱼ)² + other nonnegative terms ≥ 0.

This works when the polynomial can be decomposed.

Example: Show a²+b²+c² ≥ ab+bc+ca.
  a²+b²+c² − ab−bc−ca = ½[(a−b)²+(b−c)²+(c−a)²] ≥ 0. ✓
```

### 7.11 Tangent Line Trick

```
For a convex function f, the tangent at x = c gives:
  f(x) ≥ f(c) + f'(c)(x−c)

Use this to reduce n-variable to single-variable inequality.

Example: Prove sin x ≤ x on [0,∞).
Tangent to sin x at x=0: y = x. Since sin is concave on [0,π], sin x ≤ x. ✓
```

---

## 8. Functions & Functional Equations

### 8.1 Properties of Functions

```
Injective (one-to-one):  f(a)=f(b) ⟹ a=b
Surjective (onto):       ∀y, ∃x with f(x)=y
Bijective:               both injective and surjective

Even function:   f(−x) = f(x)   (symmetric about y-axis)
Odd function:    f(−x) = −f(x)  (symmetric about origin)
Periodic:        f(x+T) = f(x) for all x (T = period)
Monotone increasing: a < b ⟹ f(a) < f(b)
Monotone decreasing: a < b ⟹ f(a) > f(b)
```

### 8.2 Solving Functional Equations

**General Strategy:**
1. Find the domain and range constraints
2. Substitute special values: x=0, y=0, x=y, y=−x, y=1/x, x=1
3. Try to determine f(0), f(1), f(−1)
4. Look for injectivity, surjectivity, or monotonicity
5. Find the pattern; guess the form; verify

### 8.3 Cauchy's Functional Equation

```
f: ℝ → ℝ,   f(x+y) = f(x) + f(y)  for all x,y

Solutions on ℚ: f(x) = cx for some c ∈ ℝ.
With any regularity (monotone, measurable, bounded on interval):
  f(x) = cx for some c ∈ ℝ.
Without any regularity: pathological solutions exist (using axiom of choice).
```

**Proof that f(q) = cq for rational q:**
```
f(0) = f(0+0) = 2f(0) → f(0) = 0
f(n) = nf(1) for n ∈ ℕ (by induction)
f(0) = f(n+(−n)) = f(n)+f(−n) → f(−n) = −f(n)
f(1) = f(p·(1/p)) = p·f(1/p) → f(1/p) = f(1)/p
f(p/q) = p·f(1/q) = (p/q)·f(1) ✓
```

### 8.4 Classic Functional Equations

```
1. f(x+y) = f(x)+f(y)          → f(x) = cx

2. f(x+y) = f(x)f(y)           → f(x) = aˣ  (or f≡0)

3. f(xy) = f(x)+f(y)           → f(x) = c·log_a(x)  (x > 0)

4. f(xy) = f(x)f(y)            → f(x) = |x|ᵃ, or f(x) = xⁿ

5. f(x+y)+f(x−y) = 2f(x)f(y)  → f(x) = cos(cx)

6. f(x+y)f(x−y) = f(x)²−f(y)² → f(x) = sin(cx) or sinh(cx)

7. f(f(x)) = x                 → f is an involution; many solutions

8. f(x+y) = f(x)+f(y)+f(x)f(y) → g(x) = 1+f(x) satisfies g(x+y)=g(x)g(y)
                                  → f(x) = aˣ−1

9. f((x+y)/2) = (f(x)+f(y))/2  → f is linear (affine): f(x) = ax+b

10. f(x²) = f(x)²              → f(x) = |x|ᵏ or f(x) = 0 or 1
```

### 8.5 IMO-Style Functional Equations

```
Common approaches for hard FEs:
  P(x,y): denote the assertion by substituting x,y
  
  P(0,0) → find f(0)
  P(x,0) → relate f(x) and x
  P(0,y) → relate f(y) and y
  P(x,x) → find f(2x) or f(x²)
  P(x,−x) → use f(0) found earlier
  P(1,x) → relate f(1+x) to known
  
  Injectivity: if f(a)=f(b) ⟹ a=b from the equation

Example (IMO 2010 P1):
  f: ℝ → ℝ, f(⌊x⌋y) = f(x)⌊f(y)⌋ for all x,y ∈ ℝ
  → Solution: f(x) = 0 for all x, or f(x) = c for |c|≥1
```

---

## 9. Polynomials — Deep Dive

### 9.1 Basic Polynomial Theory

```
P(x) = aₙxⁿ + aₙ₋₁xⁿ⁻¹ + … + a₁x + a₀
  aₙ ≠ 0: leading coefficient
  n: degree

Division Algorithm:
  P(x) = Q(x)D(x) + R(x),  deg R < deg D  (unique Q, R)

Factor Theorem: (x−c) | P(x) ⟺ P(c) = 0

Remainder Theorem: P(x) = Q(x)(x−c) + P(c)
  → Remainder when P(x) divided by (x−c) is P(c).
```

### 9.2 Roots and Multiplicity

```
c is a root of multiplicity m if (x−c)ᵐ | P(x) but (x−c)ᵐ⁺¹ ∤ P(x).

Simple root: m=1. Double root: m=2. Etc.

If c is a root of multiplicity m:
  P(c) = P'(c) = … = P^(m−1)(c) = 0
  P^(m)(c) ≠ 0

Total degree = Σ multiplicities of all roots (over ℂ).

Conjugate Root Theorem:
  If P has real coefficients and a+bi is a root, then a−bi is also a root.

Rational Root Theorem:
  If P(x) = aₙxⁿ+…+a₀ has integer coefficients,
  any rational root p/q (lowest terms) satisfies: p | a₀, q | aₙ.
```

### 9.3 Polynomial Identities & Inequalities

```
P(x)−P(y) = (x−y)·Q(x,y)   for some polynomial Q.

xⁿ−yⁿ = (x−y)(xⁿ⁻¹+xⁿ⁻²y+…+yⁿ⁻¹)

xⁿ+yⁿ = (x+y)(xⁿ⁻¹−xⁿ⁻²y+…+yⁿ⁻¹)  [n odd]

Polynomial inequalities: A non-negative polynomial on ℝ can be written as a sum of squares.
```

### 9.4 Lagrange Interpolation

```
Given n+1 points (x₀,y₀), (x₁,y₁), …, (xₙ,yₙ) with distinct xᵢ:

Unique polynomial of degree ≤ n:
  P(x) = Σᵢ₌₀ⁿ yᵢ · Lᵢ(x)

where  Lᵢ(x) = Πⱼ≠ᵢ (x−xⱼ)/(xᵢ−xⱼ)

Note: Lᵢ(xᵢ) = 1, Lᵢ(xⱼ) = 0 for j ≠ i.
```

### 9.5 Roots of Unity & Cyclotomic Polynomials

```
n-th roots of unity: ωᵏ = e^(2πik/n) for k = 0,1,…,n−1
  ω = e^(2πi/n)  is a primitive n-th root of unity

Properties:
  ωⁿ = 1
  ω⁰+ω¹+…+ωⁿ⁻¹ = 0   (if ω ≠ 1)
  ω⁰·ω¹·…·ωⁿ⁻¹ = (−1)ⁿ⁺¹

Factorization:
  xⁿ − 1 = (x−1)(x−ω)(x−ω²)…(x−ωⁿ⁻¹) = Π_{d|n} Φ_d(x)

Cyclotomic Polynomial:
  Φₙ(x) = Π_{gcd(k,n)=1, 1≤k≤n} (x − e^(2πik/n))
  deg Φₙ = φ(n)

Examples:
  Φ₁(x) = x−1
  Φ₂(x) = x+1
  Φ₃(x) = x²+x+1
  Φ₄(x) = x²+1
  Φ₅(x) = x⁴+x³+x²+x+1
  Φ₆(x) = x²−x+1
  Φₚ(x) = xᵖ⁻¹+xᵖ⁻²+…+x+1  for prime p
```

### 9.6 Chebyshev Polynomials

```
Tₙ(cos θ) = cos(nθ)

T₀(x) = 1
T₁(x) = x
T₂(x) = 2x²−1
T₃(x) = 4x³−3x
T₄(x) = 8x⁴−8x²+1

Recurrence: Tₙ₊₁(x) = 2x·Tₙ(x) − Tₙ₋₁(x)

Roots of Tₙ: x = cos((2k−1)π/(2n)) for k = 1,…,n
These are the Chebyshev nodes.

Extremal property: Among monic degree-n polynomials, (1/2ⁿ⁻¹)Tₙ has smallest max on [−1,1].
```

### 9.7 Polynomial Divisibility in Number Theory

```
If P(x) has integer coefficients:
  a−b | P(a)−P(b)   for any integers a,b.

Proof: P(a)−P(b) = Σcₖ(aᵏ−bᵏ) and (a−b) | (aᵏ−bᵏ) for all k.

Application: If P has integer coefficients and integer roots,
  then P(n) is divisible by the product of (n−rᵢ) for roots rᵢ.
```

### 9.8 Eisenstein's Criterion (Irreducibility)

```
P(x) = aₙxⁿ + … + a₁x + a₀ ∈ ℤ[x] is irreducible over ℚ if
there exists prime p such that:
  • p | aᵢ for i = 0,1,…,n−1
  • p ∤ aₙ
  • p² ∤ a₀

Example: x⁴+2x+4 — use p=2: 2|4, 2|2, 2|0, 2∤1, 4∤4... wait, 4|4 fails.
Better example: x⁵−4x+2 — p=2: 2|4, 2|2, 2∤1, 4∤2. Irreducible. ✓
```

---

## 10. Sequences & Series

### 10.1 Arithmetic Progressions (AP)

```
General term: aₙ = a + (n−1)d
Sum of n terms: Sₙ = n(a+l)/2 = n(2a+(n−1)d)/2
  where a = first term, d = common difference, l = last term
```

### 10.2 Geometric Progressions (GP)

```
General term: aₙ = a·rⁿ⁻¹
Sum of n terms: Sₙ = a(1−rⁿ)/(1−r)  (r ≠ 1)
Sum to infinity: S∞ = a/(1−r)  (|r| < 1)
```

### 10.3 Important Series

```
Σₖ₌₁ⁿ k = n(n+1)/2
Σₖ₌₁ⁿ k² = n(n+1)(2n+1)/6
Σₖ₌₁ⁿ k³ = [n(n+1)/2]²
Σₖ₌₁ⁿ k⁴ = n(n+1)(2n+1)(3n²+3n−1)/30

Telescoping:
  Σ 1/(k(k+1)) = Σ [1/k − 1/(k+1)] = 1 − 1/(n+1) = n/(n+1)

Partial Fractions:
  1/(k(k+r)) = (1/r)[1/k − 1/(k+r)]
```

### 10.4 Linear Recurrences

```
Homogeneous linear recurrence: aₙ = c₁aₙ₋₁ + c₂aₙ₋₂ + … + cₖaₙ₋ₖ

Characteristic equation: xᵏ = c₁xᵏ⁻¹ + … + cₖ
Roots r₁,r₂,…,rₖ:
  If distinct: aₙ = A₁r₁ⁿ + A₂r₂ⁿ + … + Aₖrₖⁿ
  If root r has multiplicity m: contributes (A+Bn+Cn²+…)rⁿ

Fibonacci sequence: Fₙ = Fₙ₋₁ + Fₙ₋₂, F₁=F₂=1
  Char equation: r² = r+1, roots φ = (1+√5)/2, ψ = (1−√5)/2
  Closed form (Binet): Fₙ = (φⁿ−ψⁿ)/√5

Fibonacci identities:
  Fₘ₊ₙ = FₘFₙ₊₁ + Fₘ₋₁Fₙ
  F₁+F₂+…+Fₙ = Fₙ₊₂ − 1
  F₁²+F₂²+…+Fₙ² = FₙFₙ₊₁
  gcd(Fₘ,Fₙ) = F_{gcd(m,n)}
  Fₙ² − Fₙ₋₁Fₙ₊₁ = (−1)ⁿ⁻¹   [Cassini's identity]
```

### 10.5 Special Sequences

```
Triangular numbers: Tₙ = n(n+1)/2 = 1,3,6,10,15,…
Square numbers: Sₙ = n² = 1,4,9,16,25,…
Pentagonal numbers: Pₙ = n(3n−1)/2 = 1,5,12,22,35,…

Relations:
  Every triangular number × 8 + 1 is a perfect square.
  Sum of first n odd numbers = n².
  Tₙ₋₁ + Tₙ = n²
```

---

## 11. Trigonometry — Olympiad Level

### 11.1 Basic Identities

```
sin²θ + cos²θ = 1
tan²θ + 1 = sec²θ
cot²θ + 1 = csc²θ

sin(A±B) = sin A cos B ± cos A sin B
cos(A±B) = cos A cos B ∓ sin A sin B
tan(A±B) = (tan A ± tan B)/(1 ∓ tan A tan B)
```

### 11.2 Double & Triple Angle Formulas

```
sin 2A = 2 sin A cos A
cos 2A = cos²A − sin²A = 2cos²A−1 = 1−2sin²A
tan 2A = 2tan A/(1−tan²A)

sin 3A = 3sin A − 4sin³A
cos 3A = 4cos³A − 3cos A
tan 3A = (3tan A − tan³A)/(1 − 3tan²A)

sin 4A = 4 sin A cos A(1 − 2sin²A)
cos 4A = 8cos⁴A − 8cos²A + 1
```

### 11.3 Half-Angle Formulas

```
sin²(A/2) = (1−cos A)/2    → sin(A/2) = ±√[(1−cos A)/2]
cos²(A/2) = (1+cos A)/2    → cos(A/2) = ±√[(1+cos A)/2]
tan(A/2) = sin A/(1+cos A) = (1−cos A)/sin A = ±√[(1−cos A)/(1+cos A)]
```

### 11.4 Product-to-Sum & Sum-to-Product

```
Product to Sum:
  sin A cos B = ½[sin(A+B) + sin(A−B)]
  cos A cos B = ½[cos(A−B) + cos(A+B)]
  sin A sin B = ½[cos(A−B) − cos(A+B)]

Sum to Product:
  sin A + sin B = 2 sin((A+B)/2) cos((A−B)/2)
  sin A − sin B = 2 cos((A+B)/2) sin((A−B)/2)
  cos A + cos B = 2 cos((A+B)/2) cos((A−B)/2)
  cos A − cos B = −2 sin((A+B)/2) sin((A−B)/2)
```

### 11.5 Triangle-Specific Identities (A+B+C = π)

```
sin A + sin B + sin C = 4 cos(A/2) cos(B/2) cos(C/2)
cos A + cos B + cos C = 1 + 4 sin(A/2) sin(B/2) sin(C/2)
sin 2A + sin 2B + sin 2C = 4 sin A sin B sin C
cos 2A + cos 2B + cos 2C = −1 − 4 cos A cos B cos C
tan A + tan B + tan C = tan A tan B tan C
cot(A/2)+cot(B/2)+cot(C/2) = cot(A/2)cot(B/2)cot(C/2)

sin²A + sin²B + sin²C = 2(1 + cos A cos B cos C)
cos²A + cos²B + cos²C = 1 − 2cos A cos B cos C

sin A sin B sin C ≤ 3√3/8   (equality for equilateral)
cos A cos B cos C ≤ 1/8     (equality for equilateral)
```

### 11.6 Key Trigonometric Values

```
θ:      0°    30°    45°    60°    90°   120°   135°   150°   180°
sin θ:  0    1/2   √2/2  √3/2    1    √3/2   √2/2   1/2     0
cos θ:  1   √3/2  √2/2   1/2    0    −1/2  −√2/2  −√3/2   −1
tan θ:  0   1/√3   1     √3    ∞    −√3    −1    −1/√3    0

sin 18° = (√5−1)/4          cos 36° = (√5+1)/4
sin 36° = √(10−2√5)/4       cos 18° = √(10+2√5)/4
sin 15° = (√6−√2)/4         cos 15° = (√6+√2)/4
```

### 11.7 Chebyshev & Polynomial Relations

```
cos(nθ) = Tₙ(cos θ)   [Chebyshev polynomial Tₙ]

Exact values via roots of unity:
  cos(2π/5) = (√5−1)/4
  cos(2π/7) satisfies 8x³+4x²−4x−1 = 0
  cos(π/12) = (√6+√2)/4
```

---

## 12. Complex Numbers in Olympiads

### 12.1 Fundamentals

```
z = a+bi,  a,b ∈ ℝ,  i² = −1
|z| = √(a²+b²)  (modulus)
arg(z) = angle with positive real axis  (argument)
z̄ = a−bi  (conjugate)

Polar form: z = r(cos θ + i sin θ) = re^(iθ)
  |z| = r,  arg(z) = θ

Properties:
  z·z̄ = |z|²
  |z₁z₂| = |z₁||z₂|
  arg(z₁z₂) = arg z₁ + arg z₂
  (z̄₁+z̄₂) = z̄₁+z̄₂,  z̄₁·z̄₂ = z̄₁·z̄₂
```

### 12.2 De Moivre's Theorem

```
(cos θ + i sin θ)ⁿ = cos(nθ) + i sin(nθ)

zⁿ = rⁿ e^(inθ)

n-th roots of z = r·e^(iθ):
  z^(1/n) = r^(1/n) · e^(i(θ+2πk)/n)  for k = 0,1,…,n−1
```

### 12.3 Geometry with Complex Numbers

```
|z₁ − z₂| = distance between z₁ and z₂ in the plane

Rotation of z about origin by angle θ: z ↦ e^(iθ)·z

Rotation of z about point w by angle θ: z ↦ w + e^(iθ)·(z−w)

Reflection of z across real axis: z ↦ z̄

Four points z₁,z₂,z₃,z₄ are concyclic iff cross-ratio is real:
  (z₁−z₃)(z₂−z₄) / [(z₁−z₄)(z₂−z₃)] ∈ ℝ

Triangle inequality: |z₁+z₂| ≤ |z₁|+|z₂|

Centroid of z₁,z₂,z₃: G = (z₁+z₂+z₃)/3
Circumcenter on unit circle (if vertices on unit circle): O = 0
Orthocenter: H = z₁+z₂+z₃  (if circumcenter at origin)
```

### 12.4 Roots of Unity in Problems

```
1+ω+ω²+…+ωⁿ⁻¹ = 0  for ω = e^(2πi/n)

Trick for alternating sums:
  (1+x)ⁿ evaluated at ω, ω², … and averaged extracts every k-th term.

Specifically: sum of C(n,k) for k ≡ r (mod m) = (1/m)Σⱼ₌₀ᵐ⁻¹ ωʲ⁽⁻ʳ⁾(1+ωʲ)ⁿ
```

---

## 13. Graph Theory & Combinatorial Geometry

### 13.1 Graph Theory Basics

```
Graph G = (V, E)
  V = vertices (nodes), E = edges

Simple graph: no self-loops, no multiple edges
Directed graph (digraph): edges have direction
Weighted graph: edges have numerical weights

Degree of v: deg(v) = number of edges incident to v
  In-degree: deg⁻(v),  Out-degree: deg⁺(v)  [for digraphs]

Handshaking Lemma: Σ_{v∈V} deg(v) = 2|E|
  Corollary: Number of odd-degree vertices is even.
```

### 13.2 Key Graph Theory Theorems

```
Euler's Formula (connected planar graph):
    V − E + F = 2  [F includes unbounded face]

Consequences:
  E ≤ 3V − 6      (for simple planar graph, V ≥ 3)
  E ≤ 2V − 4      (for triangle-free planar graph)
  Every planar graph has a vertex of degree ≤ 5.

Euler Path/Circuit:
  Eulerian circuit (uses every edge once, returns to start):
    Exists iff graph is connected and every vertex has even degree.
  Eulerian path:
    Exists iff exactly 0 or 2 vertices have odd degree.

Hamiltonian Path/Cycle:
  No simple characterization (NP-hard in general).
  Dirac's Theorem: If V ≥ 3 and deg(v) ≥ |V|/2 for all v → Hamiltonian cycle exists.
```

### 13.3 Trees

```
A tree is a connected graph with no cycles.

Equivalent conditions (any two ⟺ tree):
  • Connected, no cycles
  • Connected, |E| = |V|−1
  • No cycles, |E| = |V|−1
  • Any two vertices connected by exactly one path
  • Connected, removing any edge disconnects it

Cayley's Formula: Number of labeled trees on n vertices = nⁿ⁻²
```

### 13.4 Graph Coloring

```
χ(G) = chromatic number = minimum colors to color vertices,
        no two adjacent vertices same color.

Four Color Theorem: Every planar graph has χ ≤ 4.
Brooks' Theorem: χ(G) ≤ Δ(G) unless G is complete or odd cycle.

χ(G) ≥ ω(G)  [clique number]
χ(G) ≥ |V|/α(G)  [independence number]
Bipartite ⟺ χ ≤ 2 ⟺ no odd cycle.
```

### 13.5 Ramsey Theory

```
R(m,n) = smallest N such that every 2-coloring of edges of K_N
          contains a red Kₘ or a blue Kₙ.

R(3,3) = 6  [famous result — among 6 people, 3 mutual friends or 3 mutual strangers]
R(3,4) = 9
R(4,4) = 18

Ramsey Bound: R(m,n) ≤ R(m−1,n) + R(m,n−1) ≤ C(m+n−2, m−1)
```

### 13.6 Combinatorial Geometry

```
Erdős–Szekeres Theorem:
  Any sequence of > mn distinct numbers contains an increasing subseq of length m+1
  or a decreasing subseq of length n+1.

Convex Position:
  N points in general position → contains ⌊log₂N⌋+1 in convex position.

Happy Ending Problem:
  Any 5 points in general position contain 4 in convex position.
  Any 9 points → 5 in convex position.

Pick's Theorem (lattice polygons):
  A = I + B/2 − 1
  A = area, I = interior lattice points, B = boundary lattice points
```

---

## 14. Probability (Olympiad Context)

### 14.1 Basic Probability

```
P(A) = |A|/|Ω|  [for equally likely outcomes]
0 ≤ P(A) ≤ 1
P(Ω) = 1, P(∅) = 0
P(Aᶜ) = 1 − P(A)
P(A∪B) = P(A)+P(B)−P(A∩B)
P(A|B) = P(A∩B)/P(B)   [conditional probability]
```

### 14.2 Independence & Expectation

```
A,B independent:  P(A∩B) = P(A)·P(B)

E[X] = Σ xᵢ P(X=xᵢ)   [expected value]
E[aX+b] = aE[X]+b
E[X+Y] = E[X]+E[Y]     [always, linearity]
E[XY] = E[X]E[Y]       [if X,Y independent]

Variance: Var(X) = E[X²]−(E[X])²

Linearity of Expectation (crucial for combinatorics):
  E[X₁+X₂+…+Xₙ] = E[X₁]+…+E[Xₙ]  regardless of dependence!
```

### 14.3 Useful Probability Results

```
Geometric probability: P = favorable length/arc/area / total

Matching Problem: P(at least one match) = 1−D(n)/n! → 1−1/e

Birthday Problem: P(all distinct among k people) = n·(n−1)·…·(n−k+1)/nᵏ
  (n = 365 days; ~50% chance of collision when k ≈ 23)
```

---

## 15. Advanced Topics & Techniques

### 15.1 The Extremal Principle

```
Strategy: Among all configurations satisfying the problem conditions,
consider one achieving a maximum or minimum.
Use properties of this extremal to derive the conclusion.

Classic applications:
  1. Minimum element in a set must have a special property.
  2. Polygon with maximum area among those satisfying a constraint.
  3. Path of minimum/maximum weight.
```

### 15.2 Invariants and Monovariants

```
Invariant: A quantity that does not change under allowed moves.
  → Prove impossibility: if start ≠ end (in terms of invariant), impossible.
  → Prove parity: check if invariant has same parity as goal state.

Monovariant: A quantity that strictly increases (or decreases) with each move.
  → Prove termination: bounded monovariant means process must stop.
  → Prove uniqueness: only one configuration achieves the extremum.

Examples:
  Invariant for 15-puzzle: parity of permutation + row of blank tile
  Monovariant for algorithms: strictly decreasing integer quantity
```

### 15.3 Coloring Arguments

```
Assign colors/labels to elements of a structure.
Show that any valid configuration must have a certain color pattern.

Classic:
  Checkerboard coloring for covering problems.
  2-coloring for bipartiteness.
  k-coloring for cycle arguments.

Example: Can you tile an 8×8 board with opposite corners removed using dominoes?
  Color like checkerboard: removes 2 squares of same color.
  Each domino covers one of each. Remaining: 32 black, 30 white (or v.v.).
  Impossible! □
```

### 15.4 Well-Ordering & Descent

```
Infinite Descent (Fermat):
  To prove no solution exists in positive integers:
  1. Assume a solution exists.
  2. Show a smaller positive integer solution would exist.
  3. By infinite descent, contradiction (no infinite decreasing sequence in ℕ).

Example: Prove √2 is irrational.
  Assume √2 = p/q with p+q minimal. Then 2q² = p², p = 2m.
  2q² = 4m², q² = 2m², so √2 = q/m with q+m < p+q. Contradiction. □
```

### 15.5 Construction Techniques

```
To prove existence:
  1. Explicit construction: give the object directly.
  2. Greedy algorithm: build step by step, making locally optimal choices.
  3. Probabilistic method: show expected value > 0 (so something must exist).
  4. Dimension argument: count degrees of freedom vs constraints.
```

### 15.6 Probabilistic Method

```
If a randomly chosen object from a class satisfies a property with positive probability,
then at least one object in the class satisfies the property.

Key tool: First moment method.
  If E[X] > 0, then P(X > 0) > 0, so X > 0 for some instance.

Lovász Local Lemma (LLL):
  If bad events A₁,…,Aₙ each have P(Aᵢ) ≤ p, and each Aᵢ is
  mutually independent of all but d other events, and ep(d+1) ≤ 1:
  P(none of Aᵢ occur) > 0.
```

### 15.7 Generating Function Techniques

```
GF: encode sequence as coefficients of power series.
EGF: encode permutation-type sequences.

Key techniques:
  → Closed forms for recurrences
  → Convolution = coefficient multiplication
  → Extracting every k-th term via roots of unity filter

Partial fractions for rational GFs:
  A/(1−ax) + B/(1−bx) → Aⁿaⁿ + Bⁿbⁿ type formulas
```

---

## 16. Classic Olympiad Problem Types

### 16.1 Find-All-Functions

```
Typical form: "Find all f: ℝ→ℝ satisfying…"
Approach:
  1. Find f(0) by setting x=y=0
  2. Determine injectivity/surjectivity
  3. Find f on integers, then rationals, then reals
  4. Verify your solution satisfies the original equation
```

### 16.2 Prove-an-Inequality

```
Typical form: "For positive reals a,b,c with a+b+c=1, prove…"
Toolkit (in order of preference):
  1. AM-GM directly
  2. Cauchy-Schwarz / Engel form
  3. Jensen (if function is convex/concave)
  4. SOS decomposition
  5. Substitution (e.g. a=x/(x+y+z))
  6. Schur, Muirhead, Chebyshev
  7. Tangent line trick
```

### 16.3 Integer Solutions (Diophantine)

```
Approaches:
  1. Modular arithmetic (reduce mod small n)
  2. Factoring (Simon's Favorite Factoring Trick: xy + x + y = (x+1)(y+1)−1)
  3. Infinite descent
  4. Bound arguments (show |solution| ≤ K, check finitely many)
  5. Pell equation for x²−Dy²=c
  6. LTE for valuation arguments
```

### 16.4 Combinatorial Existence/Impossibility

```
Approaches:
  1. Pigeonhole
  2. Coloring argument
  3. Invariant/Monovariant
  4. Counting (two-way counting)
  5. Extremal principle
  6. Probabilistic method (existence)
```

### 16.5 Geometry Proof

```
Typical goals: Prove concyclicity, concurrence, collinearity, tangency

For concyclicity: Show opposite angles sum to 180°, or equal angles subtend same arc.
For concurrence: Ceva's theorem, radical center, isogonal/isotomic.
For collinearity: Menelaus, cross-ratio, projective methods.
For tangency: Show angle = angle in alternate segment, or power of a point.
```

---

## 17. Problem-Solving Strategies

### 17.1 The Pólya Framework

```
1. UNDERSTAND the problem
   - What is given? What is to be proved or found?
   - Draw a diagram (geometry). Write out what you know.
   - Restate in your own words.

2. DEVISE a plan
   - Have you seen a similar problem?
   - Can you use a known theorem?
   - What technique seems relevant?
   - Try small cases.

3. CARRY OUT the plan
   - Execute carefully. Check each step.
   - If stuck, try a different approach.

4. LOOK BACK
   - Verify the solution.
   - Can you simplify the proof?
   - Can you generalize?
```

### 17.2 Strategy Table

| Problem Type | First Try | If Stuck |
|-------------|-----------|----------|
| Prove inequality (reals) | AM-GM, CS | Jensen, SOS, Schur |
| Functional equation | Substitute x=0,y=0 | Injectivity, monotonicity |
| Divisibility | Mod small numbers | LTE, Legendre, factoring |
| Count arrangements | Direct formula | Recursion, GF, bijection |
| Geometry: concyclic | Angle chase | Power of point, Ptolemy |
| Geometry: concurrent | Ceva | Trig Ceva, radical axis |
| Combinatorial existence | Pigeonhole | Probabilistic, extremal |
| Recursion/sequence | Characteristic eq | Generating functions |
| Number of solutions | Mod p reduction | CRT, quadratic reciprocity |

### 17.3 Substitution Tricks

```
Symmetric expressions in a,b,c:
  Let a+b+c = p, ab+bc+ca = q, abc = r (elementary symmetric polynomials)
  Express everything in terms of p,q,r.

Trigonometric substitution:
  a²+b²=1 → a=cos θ, b=sin θ
  a+b+ab=1 → a=tan(α/2), b=tan(β/2) ... (various triangle substitutions)

For a+b+c=1, a,b,c≥0:
  a=x/(x+y+z), etc. or use barycentric-like approach.

t-substitution for tan(x/2):
  sin x = 2t/(1+t²), cos x = (1−t²)/(1+t²), t = tan(x/2)
```

### 17.4 Number Theory Tricks

```
For divisibility by 9: Sum of digits ≡ n (mod 9)
For divisibility by 11: Alternating sum of digits ≡ n (mod 11)
For divisibility by 3: Sum of digits divisible by 3
Casting out nines: Reduce computation mod 9 for checks.

Modular inverse: a⁻¹ ≡ a^(p−2) (mod p) for prime p.
                 Or use extended Euclidean algorithm.

Lifting: If f(a) ≡ 0 (mod pᵏ) and f'(a) ≢ 0 (mod p),
         then unique lift to solution mod pᵏ⁺¹. (Hensel's Lemma)
```

---

## 18. Common Mistakes & Pitfalls

### 18.1 Logical Errors

```
❌ Proving P(n+1) → P(n) instead of P(n) → P(n+1) in induction.
❌ Using the conclusion in the proof (circular reasoning).
❌ Claiming "clearly" for things that need proof.
❌ Dividing by an expression that could be zero.
❌ Losing solutions when squaring both sides.
❌ Treating "or" as exclusive (unless specified).
❌ Not checking the base case in induction.
❌ Not verifying the equality condition matches.
```

### 18.2 Algebra Errors

```
❌ (a+b)² = a²+b²  [missing 2ab]
❌ √(a+b) = √a+√b  [false in general]
❌ Canceling in (a/b)/(c/d) without checking c,d≠0
❌ Forgetting ± when taking square roots
❌ Missing negative solutions in modular arithmetic
```

### 18.3 Geometry Errors

```
❌ Assuming a diagram is accurate (drawn to scale)
❌ Not considering both cases when a point could be on either side
❌ Forgetting sign conventions in signed ratios (Menelaus)
❌ Applying Ceva without verifying concurrence (not just product = 1)
❌ Misidentifying similar triangles (wrong correspondence of vertices)
```

### 18.4 Inequality Errors

```
❌ Forgetting to check equality condition (needed to confirm tightness)
❌ Applying AM-GM to mixed signs (it requires non-negative reals)
❌ Confusing ≥ and > (equality cases matter!)
❌ Not normalizing before applying Cauchy-Schwarz
❌ Muirhead: inequality only valid for symmetric sums, not with constraints
```

---

## 19. Topic-Wise Practice Problems

### 19.1 Algebra Practice

```
1. If a+b+c = 0, prove a³+b³+c³ = 3abc.
2. Find all real x satisfying x⁴ − 3x² + 2 = 0.
3. Prove that for positive reals a,b,c: (a+b)(b+c)(c+a) ≥ 8abc.
4. If roots of x³−px²+qx−r = 0 are in AP, show 2p³ = 9pq−27r.
5. Find the minimum value of (a²+b²)/(ab) for positive a,b.
```

### 19.2 Number Theory Practice

```
1. Prove that for any integer n, n(n+1)(n+2) is divisible by 6.
2. Find all positive integers n such that 2ⁿ−1 is divisible by 7.
3. Prove there are infinitely many primes of the form 4k+3.
4. Find the last two digits of 7¹⁰⁰.
5. Solve in integers: x² + y² = z².
6. Show that n⁴+4ⁿ is composite for all integers n > 1.  [Sophie Germain]
7. Prove gcd(Fₘ, Fₙ) = F_{gcd(m,n)} for Fibonacci numbers.
8. Find all integer solutions to x² − 2y² = 1.  [Pell equation]
```

### 19.3 Combinatorics Practice

```
1. How many ways to arrange letters of MISSISSIPPI?
2. Prove: Σₖ₌₀ⁿ C(n,k)² = C(2n,n).
3. In how many ways can 10 people sit at a round table if A and B must not be adjacent?
4. Show by induction: C(n,0)+C(n,1)+…+C(n,n) = 2ⁿ.
5. How many strings of 0s and 1s of length 10 have no two consecutive 1s?  [Fibonacci!]
6. Find the number of derangements of {1,2,3,4,5}.
7. Prove: Among any 6 people, there are 3 mutual acquaintances or 3 mutual strangers.  [R(3,3)=6]
8. How many ways to tile a 2×n board with 1×2 dominoes?
```

### 19.4 Geometry Practice

```
1. In ΔABC, prove the angle bisectors are concurrent (Incenter exists).
2. Prove: In any triangle, the sum of altitudes is at most 3√3R/2.
3. Prove Ptolemy's theorem for cyclic quadrilaterals.
4. Show: For any triangle, OI² = R²−2Rr.  [Euler's formula]
5. Let H be orthocenter of ΔABC. Prove AH = 2·OM_A where O is circumcenter, M_A is midpoint of BC.
6. In a cyclic quadrilateral ABCD, prove AB·CD + BC·AD = AC·BD.  [Ptolemy]
7. Prove that the nine-point circle is tangent to the incircle.  [Feuerbach]
8. In ΔABC, if angle bisector from A has length t_a, prove t_a = 2bc cos(A/2)/(b+c).
```

### 19.5 Inequalities Practice

```
1. Prove a²+b²+c² ≥ ab+bc+ca for all real a,b,c.
2. Prove: (a+b+c)/3 ≥ ∛(abc) for non-negative a,b,c.
3. Prove: (a/b)+(b/c)+(c/a) ≥ 3 for positive a,b,c.
4. Prove Cauchy-Schwarz: (Σaᵢ²)(Σbᵢ²) ≥ (Σaᵢbᵢ)².
5. For positive reals with abc=1, prove a+b+c ≥ ab+bc+ca.
6. For a,b,c > 0 with a+b+c=1, prove 1/a + 1/b + 1/c ≥ 9.
7. Prove: a³+b³+c³ ≥ a²b+b²c+c²a for non-negative a,b,c.
8. For a,b,c > 0: (a+b)(b+c)(c+a) ≥ 8(a+b+c)(ab+bc+ca)/9. [hard]
```

---

## 20. Recommended Resources & Study Plan

### 20.1 Essential Books by Level

#### Beginner (Start Here)

| Book | Author | Focus |
|------|--------|-------|
| Mathematical Circles | Fomin, Genkin, Itenberg | All topics, very gentle |
| Problem Solving Strategies | Arthur Engel | Comprehensive, with solutions |
| Introduction to Counting & Probability | David Patrick (AoPS) | Combinatorics |
| Introduction to Number Theory | Mathew Crawford (AoPS) | Number Theory |
| Introduction to Geometry | Richard Rusczyk (AoPS) | Geometry |

#### Intermediate

| Book | Author | Focus |
|------|--------|-------|
| The Art and Craft of Problem Solving | Paul Zeitz | Strategy + all topics |
| Inequalities | Mildorf | Inequalities |
| Geometry Revisited | Coxeter & Greitzer | Classical geometry |
| Problems in Combinatorics | Bóna | Combinatorics |
| 104 Number Theory Problems | Andreescu, Andrica, Feng | Number Theory |

#### Advanced (Olympiad Level)

| Book | Author | Focus |
|------|--------|-------|
| Problems from the Book | Andreescu & Dospinescu | Mixed, hard |
| Algebraic Inequalities | Sedrakyan | Inequalities |
| Projective Geometry | Coxeter | Geometry |
| An Introduction to the Theory of Numbers | Hardy & Wright | Number Theory |
| Combinatorics: Topics, Techniques, Algorithms | Cameron | Combinatorics |

### 20.2 Online Resources

```
• Art of Problem Solving (AoPS): artofproblemsolving.com
  - Forums with discussion of every olympiad problem
  - Alcumus adaptive practice system

• IMO Official: imo-official.org
  - All past IMO problems and solutions

• Brilliant.org: brilliant.org
  - Interactive problems and courses

• Evan Chen's website: web.evanchen.cc
  - Handouts, lecture notes (highly recommended)

• AOPS Wiki: artofproblemsolving.com/wiki
  - Encyclopedia of olympiad mathematics

• Codeforces / Mathoverflow (for advanced discussion)
```

### 20.3 Past Papers to Practice

```
Recommended order:
1. IOQM past papers (2019–present)
2. RMO past papers (2010–present)
3. INMO past papers (2005–present)
4. CRUX Mathematicorum problems
5. USAMO / APMO problems
6. IMO Shortlist problems (A, C, N, G categories)
7. IMO problems (1959–present)
```

### 20.4 12-Month Study Plan

```
Month 1–2: Algebra Foundations
  → Polynomials, Vieta's, symmetric functions
  → Solve 3 problems/day from AoPS or Engel

Month 3–4: Number Theory
  → Modular arithmetic, Fermat, Euler, CRT
  → Diophantine equations

Month 5–6: Combinatorics
  → Counting, bijections, IE, pigeonhole
  → Generating functions

Month 7–8: Geometry
  → Triangles, circles, Ceva/Menelaus
  → Practice diagram-free proofs

Month 9–10: Inequalities & Advanced Algebra
  → AM-GM, CS, Jensen, SOS
  → Functional equations

Month 11–12: Integration & Mock Olympiads
  → Mixed topic practice
  → Full timed mock tests
  → Review weak areas
```

### 20.5 Daily Practice Routine

```
Daily (2–3 hours):
  • 30 min: Review theory/formulas
  • 60 min: Attempt 2 new problems (unseen)
  • 30 min: Read and understand 1–2 official solutions
  • 20 min: Write up one full solution neatly

Weekly:
  • 1 full mock olympiad (3–4 hour session)
  • Review all problems attempted that week
  • Note recurring mistakes

Monthly:
  • Assess which topics need more work
  • Read 1 chapter from a book
  • Try problems from a new competition
```

---

## Appendix: Quick Formula Sheet

```
══════════════════════════════════════════════════
ALGEBRA
  (a+b)³ = a³+3a²b+3ab²+b³
  a³+b³+c³−3abc = (a+b+c)(a²+b²+c²−ab−bc−ca)
  Vieta: e₁=−a_{n-1}/aₙ, e₂=+a_{n-2}/aₙ, ...

NUMBER THEORY
  aᵖ⁻¹ ≡ 1 (mod p)  [Fermat, gcd(a,p)=1]
  a^φ(n) ≡ 1 (mod n) [Euler, gcd(a,n)=1]
  (p-1)! ≡ -1 (mod p) [Wilson]
  τ(n) = Π(aᵢ+1) if n=Πpᵢ^aᵢ

COMBINATORICS
  P(n,r) = n!/(n-r)!
  C(n,r) = n!/(r!(n-r)!)
  D(n) ≈ n!/e
  Catalan: Cₙ = C(2n,n)/(n+1)

GEOMETRY
  Heron: A = √(s(s-a)(s-b)(s-c))
  Circumradius: R = abc/(4A)
  Inradius: r = A/s
  Ceva: (AF/FB)(BD/DC)(CE/EA) = 1
  Ptolemy: AC·BD = AB·CD+AD·BC

INEQUALITIES
  AM ≥ GM ≥ HM
  Cauchy-Schwarz: (Σaᵢ²)(Σbᵢ²) ≥ (Σaᵢbᵢ)²
  Jensen: f(Σwᵢxᵢ) ≤ Σwᵢf(xᵢ) for convex f

TRIGONOMETRY (Triangle A+B+C=π)
  sin A + sin B + sin C = 4cos(A/2)cos(B/2)cos(C/2)
  tan A + tan B + tan C = tan A tan B tan C
══════════════════════════════════════════════════
```

---

*This document is a comprehensive reference for Class 12 Math Olympiad preparation.*
*Covering RMO · INMO · IMO pathways — compiled for serious aspirants.*

**Best of luck! 🏆**