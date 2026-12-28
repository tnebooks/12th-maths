---
title: "Discrete Mathematics"
categories:
  - discrete-mathematics
weight: 12
summary: "Covers binary operations on non-empty sets and their algebraic properties (closure, commutativity, associativity, identity, and inverse), join and meet operations on Boolean matrices, and modular arithmetic. Introduces mathematical logic, including statements and truth values, compound statements, logical connectives (negation, conjunction, disjunction, conditional, biconditional, exclusive OR), truth tables, tautology, contradiction, contingency, principle of duality, and logical equivalence."
references:
  videos:
    - custom:
        title: "MC22_Discrete mathematics"
        desc: "Introduction > Discrete mathematics"
        url: "https://d1fiv8ydi7ukjo.cloudfront.net/manarkeni/video/dd3678bd-039e-42a5-8214-07c2a0548670.mp4"
    - custom:
        title: "MC21_Binary Operations"
        desc: "Binary Operations > Definitions > Binary operations"
        url: "https://d1fiv8ydi7ukjo.cloudfront.net/manarkeni/video/9a120ac5-20e4-40ad-9d50-374dbe4f2820.mp4"
    - custom:
        title: "Binary Operations"
        desc: "Binary Operations > Some more properties of a binary operation > Some more properties of a binary operation-commutative property"
        url: "https://d1fiv8ydi7ukjo.cloudfront.net/manarkeni/video/f8cabcd0-0d47-11ef-b433-f38e92781602.mp4"
    - custom:
        title: "Modular Arithmetic"
        desc: "Binary Operations > Modular arithmetic > Modular arithmetic and binary operations"
        url: "https://d1fiv8ydi7ukjo.cloudfront.net/manarkeni/video/34ffd170-eccf-11ee-9234-139e0204f298.mp4"
    - custom:
        title: "History of mathematical logic"
        desc: "Mathematical Logic > Statement and its truth value > Statement and its truth value-table introduction"
        url: "https://d1fiv8ydi7ukjo.cloudfront.net/manarkeni/video/159aec77-8b02-46ee-888d-de06c3fc7c4f.mp4"
    - custom:
        title: "Statement and its truth value"
        desc: "Mathematical Logic > Statement and its truth value > Statement and its truth value-table introduction"
        url: "https://d1fiv8ydi7ukjo.cloudfront.net/manarkeni/video/2d419ceb-31a2-46a3-80f3-d4eaac1b70eb.mp4"
    - custom:
        title: "Compound statements , logical connectives and truth tables"
        desc: "Mathematical Logic > Compound statements ,logical connectives and truth tables > Compound statements ,logical connectives and truth tables-and,or,not,xor"
        url: "https://d1fiv8ydi7ukjo.cloudfront.net/manarkeni/video/cb648c42-8058-42e8-be77-6cfd058786fe.mp4"
    - custom:
        title: "Tautology and Contradiction"
        desc: "Mathematical Logic > Tautology,contradiction and contigency"
        url: "https://d1fiv8ydi7ukjo.cloudfront.net/manarkeni/video/d7ab63d0-b7ef-4467-97fa-baa77ead9820.mp4"
    - custom:
        title: "Contingency"
        desc: "Mathematical Logic > Tautology,contradiction and contigency"
        url: "https://d1fiv8ydi7ukjo.cloudfront.net/manarkeni/video/ebf9844c-0943-44de-8514-8fb07c378752.mp4"
    - custom:
        title: "Logical Equivalence"
        desc: "Mathematical Logic > Logical equivalence > Logical equivalence- proof by constructing table"
        url: "https://d1fiv8ydi7ukjo.cloudfront.net/manarkeni/video/fb8ef8bb-c412-4400-8991-67da0d58f9eb.mp4"
    - youtube: VzsAehzmjrU
    - youtube: M42uDLGRSpI
    - youtube: JQBRzsPhw2w
    - youtube: UiGu57JzLkE
  links:
    - "[Logic Gates & Truth Table Simulator - Logic.ly](https://logic.ly/demo/)"
    - "[Truth Table Interactive Explorer - GeoGebra](https://www.geogebra.org/m/dhc32dx8)"
    - "[Conditional and Biconditional Logic Explorer - GeoGebra](https://www.geogebra.org/m/ync55bws)"
    - "[Logic and Paradoxes Interactive Course - Mathigon](https://mathigon.org/world/Logic_and_Paradoxes)"
  books:
    - b1:
        title: "Discrete Mathematics: An Open Introduction — Chapter 1: Logic and Proofs"
        authors:
          - "Oscar Levin"
        publisher: "Open Math Books"
        edition: "4th Edition"
        url: "https://discrete.openmathbooks.org/dmoi4/ch_logic.html"
    - b2:
        title: "Contemporary Mathematics — Chapter 2: Logic & Section 3.7: Clock Arithmetic"
        authors:
          - "Donna Kirk"
        publisher: "OpenStax"
        url: "https://openstax.org/books/contemporary-mathematics/pages/2-introduction"
---
# Chapter 12: Discrete Mathematics
  
> "Young man, in mathematics you don't understand things. You just get used to them." — **John von Neumann**
  
## 12.1 Introduction
  
![John von Neumann (1903–1957)](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQ6M_ZwIaKaLZSSeW6YqavyD24A_Y41mUR5Vdzjbqr4lg&s)
*John von Neumann (1903–1957)*
  
Mathematics can be broadly classified into two categories:
  
* **Continuous Mathematics:** Based upon the set of real numbers $\mathbb{R}$, which is uncountably infinite. Between any two real numbers, there are uncountably infinitely many real numbers.
* **Discrete Mathematics:** Involves distinct values which are either finite or countably infinite; i.e., between any two points there are finite or countably infinite points.
  
### Symbols
  
| Symbol | Meaning |
| --- | --- |
| $\in$ | belongs to |
| $\ni$ | such that |
| $\forall$ | for every |
| $\implies$ | implies |
| $\exists$ | there exists |
  
### Learning Objectives
  
Upon completion of this chapter, students will be able to:
  
* Define binary operation and examine various properties.
* Define binary operation on Boolean matrices and verify various properties.
* Define binary operation on modular classes and examine various properties.
* Identify simple and compound statements.
* Define logical connectives and construct truth tables.
* Identify tautology, contradiction, and contingency.
* Establish logical equivalence and apply the duality principle.
  
## 12.2 Binary Operations
  
### 12.2.1 Definitions
  
#### Definition 12.1
  
Any operation $*$ defined on a non-empty set $S$ is called a **binary operation** on $S$ if:
  
1. The operation $*$ is defined for every ordered pair $(a, b) \in S \times S$.
2. It assigns a unique element $a * b \in S$ to every ordered pair $(a, b) \in S \times S$.
  
$$*: S \times S \to S; \qquad *(a, b) = a * b \in S$$
  
#### Definition 12.2
  
Any non-empty set on which one or more binary operations are defined is called an **algebraic structure**.
  
![Fig. 12.1: Binary operation mapping (a, b) to a*b in S](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQ6M_ZwIaKaLZSSeW6YqavyD24A_Y41mUR5Vdzjbqr4lg&s)
*Fig. 12.1: Binary operation $*$ on set $S$*
  
| Operation \ Number System | $\mathbb{N}$ | $\mathbb{Z}$ | $\mathbb{Q}$ | $\mathbb{R}$ | $\mathbb{C}$ | $\mathbb{Q}\setminus\{0\}$ | $\mathbb{R}\setminus\{0\}$ | $\mathbb{C}\setminus\{0\}$ |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| $+$ | Binary | Binary | Binary | Binary | Binary | Not Binary | Not Binary | Not Binary |
| $-$ | Not Binary | Binary | Binary | Binary | Binary | Not Binary | Not Binary | Not Binary |
| $\times$ | Binary | Binary | Binary | Binary | Binary | Binary | Binary | Binary |
| $\div$ | Not Binary | Not Binary | Not Binary | Not Binary | Not Binary | Binary | Binary | Binary |
  
*Table 12.1*
  
### 12.2.2 Properties of a Binary Operation
  
* **Commutative:** $a * b = b * a, \;\forall a, b \in S$
* **Associative:** $a * (b * c) = (a * b) * c, \;\forall a, b, c \in S$
* **Identity:** $\exists e \in S \ni a * e = e * a = a, \;\forall a \in S$
* **Inverse:** $\forall a \in S, \;\exists b \in S \ni a * b = b * a = e$ (denoted $b = a^{-1}$)
  
#### Theorem 12.1 (Uniqueness of Identity)
  
In an algebraic structure, the identity element (if it exists) must be unique.
  
#### Theorem 12.2 (Uniqueness of Inverse)
  
In an algebraic structure, the inverse of an element (if it exists) must be unique.
  
### 12.2.3 Binary Operations on Boolean Matrices
  
#### Definition 12.3
  
A **Boolean Matrix** is a real matrix whose entries are either $0$ or $1$.
  
#### Definition 12.4 (Join)
  
$$A \vee B = [a_{ij} \vee b_{ij}], \qquad a_{ij} \vee b_{ij} = \max\{a_{ij}, b_{ij}\}$$
  
#### Definition 12.5 (Meet)
  
$$A \wedge B = [a_{ij} \wedge b_{ij}], \qquad a_{ij} \wedge b_{ij} = \min\{a_{ij}, b_{ij}\}$$
  
### 12.2.4 Modular Arithmetic
  
![QR Code - UMQL5](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQ6M_ZwIaKaLZSSeW6YqavyD24A_Y41mUR5Vdzjbqr4lg&s)
*QR Code: UMQL5*
  
For a positive integer $n > 1$ (modulus), $a \equiv b \pmod n$ means $a - b = nk$ for some $k \in \mathbb{Z}$.
  
#### Definition 12.6
  
For $a, b \in \mathbb{Z}_n$:
  
* **Addition modulo $n$:** $a +_n b =$ remainder of $a + b$ on division by $n$.
* **Multiplication modulo $n$:** $a \times_n b =$ remainder of $a \times b$ on division by $n$.
  
### Example 12.9: Addition modulo $5$ on $\mathbb{Z}_5$
  
| $+_5$ | $0$ | $1$ | $2$ | $3$ | $4$ |
| --- | --- | --- | --- | --- | --- |
| $0$ | $0$ | $1$ | $2$ | $3$ | $4$ |
| $1$ | $1$ | $2$ | $3$ | $4$ | $0$ |
| $2$ | $2$ | $3$ | $4$ | $0$ | $1$ |
| $3$ | $3$ | $4$ | $0$ | $1$ | $2$ |
| $4$ | $4$ | $0$ | $1$ | $2$ | $3$ |
  
*Table 12.2*
  
### Example 12.10: Multiplication modulo $11$ on $A = \{1, 3, 4, 5, 9\}$
  
| $\times_{11}$ | $1$ | $3$ | $4$ | $5$ | $9$ |
| --- | --- | --- | --- | --- | --- |
| $1$ | $1$ | $3$ | $4$ | $5$ | $9$ |
| $3$ | $3$ | $9$ | $1$ | $4$ | $5$ |
| $4$ | $4$ | $1$ | $5$ | $9$ | $3$ |
| $5$ | $5$ | $4$ | $9$ | $3$ | $1$ |
| $9$ | $9$ | $5$ | $3$ | $1$ | $4$ |
  
*Table 12.3*
  
### EXERCISE 12.1
  
1. Determine whether $*$ is a binary operation on the sets given below:
   * (i) $a * b = a \cdot |b|$ on $\mathbb{R}$
   * (ii) $a * b = \min(a, b)$ on $A = \{1, 2, 3, 4, 5\}$
   * (iii) $a * b = a\sqrt{b}$ on $\mathbb{R}$
2. On $\mathbb{Z}$, define $*$ by $m * n = m^n + n^m, \;\forall m, n \in \mathbb{Z}$. Is $*$ binary on $\mathbb{Z}$?
3. Let $*$ be defined on $\mathbb{R}$ by $a * b = a + b + ab - 7$. Is $*$ binary on $\mathbb{R}$? If so, find $3 * \left(\frac{-7}{15}\right)$.
4. Let $A = \{a + \sqrt{5}b : a, b \in \mathbb{Z}\}$. Check whether usual multiplication is a binary operation on $A$.
5. (i) On $\mathbb{Q}$, define $a * b = \frac{a + b}{2}$. Examine closure, commutative, and associative properties.
   (ii) Examine existence of identity and inverse for the same operation.
6. Fill in the table so that $*$ on $A = \{a, b, c\}$ is commutative:
  
| $*$ | $a$ | $b$ | $c$ |
| --- | --- | --- | --- |
| $a$ | $b$ | | |
| $b$ | $c$ | $b$ | $a$ |
| $c$ | $a$ | | $c$ |
  
7. Consider the binary operation $*$ on $A = \{a, b, c, d\}$ given by:
  
| $*$ | $a$ | $b$ | $c$ | $d$ |
| --- | --- | --- | --- | --- |
| $a$ | $a$ | $c$ | $b$ | $d$ |
| $b$ | $d$ | $a$ | $b$ | $c$ |
| $c$ | $c$ | $d$ | $a$ | $a$ |
| $d$ | $d$ | $b$ | $a$ | $c$ |
  
Is it commutative and associative?
8. For Boolean matrices $A = \begin{pmatrix} 1 & 0 & 1 & 0 \\ 0 & 1 & 0 & 1 \\ 1 & 0 & 0 & 1 \end{pmatrix}$, $B = \begin{pmatrix} 0 & 1 & 0 & 1 \\ 1 & 0 & 1 & 0 \\ 1 & 0 & 0 & 1 \end{pmatrix}$, $C = \begin{pmatrix} 1 & 1 & 0 & 1 \\ 0 & 1 & 1 & 0 \\ 1 & 1 & 1 & 1 \end{pmatrix}$, find:
   (i) $A \vee B$, (ii) $A \wedge B$, (iii) $(A \vee B) \wedge C$, (iv) $(A \wedge B) \vee C$.
9. (i) Let $M = \left\{\begin{pmatrix} x & x \\ x & x \end{pmatrix} : x \in \mathbb{R} - \{0\}\right\}$ with matrix multiplication $*$. Check closure, commutativity, and associativity.
   (ii) Check existence of identity and inverse.
10. (i) Let $A = \mathbb{Q} \setminus \{1\}$ with $x * y = x + y - xy$. Check closure, commutativity, and associativity.
    (ii) Check existence of identity and inverse.
  
## 12.3 Mathematical Logic
  
![George Boole (1815–1864)](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQ6M_ZwIaKaLZSSeW6YqavyD24A_Y41mUR5Vdzjbqr4lg&s)
*George Boole (1815–1864)*
  
### 12.3.1 Statement and its Truth Value
  
![QR Code - PY1CA](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQ6M_ZwIaKaLZSSeW6YqavyD24A_Y41mUR5Vdzjbqr4lg&s)
*QR Code: PY1CA*
  
#### Definition 12.7
  
Any declarative sentence is called a **statement** or **proposition** if it is either true ($\mathbb{T}$ or $1$) or false ($\mathbb{F}$ or $0$), but not both.
  
### 12.3.2 Logical Connectives and Truth Tables
  
* **Negation** ($\neg p$): Opposite truth value of $p$.
* **Conjunction** ($p \wedge q$): True iff both $p$ and $q$ are True.
* **Disjunction** ($p \vee q$): False iff both $p$ and $q$ are False.
* **Conditional** ($p \to q$): False iff $p$ is True and $q$ is False.
  * Converse: $q \to p$
  * Inverse: $\neg p \to \neg q$
  * Contrapositive: $\neg q \to \neg p$
* **Bi-conditional** ($p \leftrightarrow q$): True iff $p$ and $q$ have the same truth value.
* **Exclusive OR** ($p \bar{\vee} q$): True iff either $p$ or $q$ is True, but not both.
  
![QR Code - 890T43](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQ6M_ZwIaKaLZSSeW6YqavyD24A_Y41mUR5Vdzjbqr4lg&s)
*QR Code: 890T43*
  
| $p$ | $q$ | $\neg p$ | $p \wedge q$ | $p \vee q$ | $p \to q$ | $p \leftrightarrow q$ | $p \bar{\vee} q$ |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T | T | F | T | T | T | T | F |
| T | F | F | F | T | F | F | T |
| F | T | T | F | T | T | F | T |
| F | F | T | F | F | T | T | F |
  
*Combined Truth Table (Tables 12.4–12.9)*
  
### 12.3.3 Tautology, Contradiction, and Contingency
  
* **Tautology ($\mathbb{T}$):** Always True irrespective of component truth values (e.g., $p \vee \neg p$).
* **Contradiction ($\mathbb{F}$):** Always False irrespective of component truth values (e.g., $p \wedge \neg p$).
* **Contingency:** Neither a tautology nor a contradiction.
  
### 12.3.4 Duality
  
The **dual** of a statement formula is obtained by replacing $\vee$ with $\wedge$, $\wedge$ with $\vee$, $\mathbb{T}$ with $\mathbb{F}$, and $\mathbb{F}$ with $\mathbb{T}$. The symbol $\neg$ is unchanged.
  
### 12.3.5 Logical Equivalence Laws
  
* **Idempotent:** $p \vee p \equiv p$; $p \wedge p \equiv p$
* **Commutative:** $p \vee q \equiv q \vee p$; $p \wedge q \equiv q \wedge p$
* **Associative:** $p \vee (q \vee r) \equiv (p \vee q) \vee r$; $p \wedge (q \wedge r) \equiv (p \wedge q) \wedge r$
* **Distributive:** $p \vee (q \wedge r) \equiv (p \vee q) \wedge (p \vee r)$; $p \wedge (q \vee r) \equiv (p \wedge q) \vee (p \wedge r)$
* **Identity:** $p \vee \mathbb{F} \equiv p$, $p \vee \mathbb{T} \equiv \mathbb{T}$; $p \wedge \mathbb{T} \equiv p$, $p \wedge \mathbb{F} \equiv \mathbb{F}$
* **Complement:** $p \vee \neg p \equiv \mathbb{T}$, $p \wedge \neg p \equiv \mathbb{F}$; $\neg \mathbb{T} \equiv \mathbb{F}$, $\neg \mathbb{F} \equiv \mathbb{T}$
* **Involution:** $\neg(\neg p) \equiv p$
* **De Morgan's:** $\neg(p \wedge q) \equiv \neg p \vee \neg q$; $\neg(p \vee q) \equiv \neg p \wedge \neg q$
* **Absorption:** $p \vee (p \wedge q) \equiv p$; $p \wedge (p \vee q) \equiv p$
  
### EXERCISE 12.2
  
1. Let $p$: Jupiter is a planet, $q$: India is an island. Give verbal sentences for: (i) $\neg p$, (ii) $p \wedge \neg q$, (iii) $\neg p \vee q$, (iv) $p \to \neg q$, (v) $p \leftrightarrow q$.
2. Write in symbolic form using $p$ and $q$:
   (i) 19 is not a prime number and all angles of a triangle are equal.
   (ii) 19 is a prime number or all angles of a triangle are not equal.
   (iii) 19 is a prime number and all angles of a triangle are equal.
   (iv) 19 is not a prime number.
3. Determine truth values:
   (i) If $6+2=5$, then milk is white.
   (ii) China is in Europe or $\sqrt{3}$ is an integer.
   (iii) It is not true that $5+5=9$ or Earth is a planet.
   (iv) 11 is prime and all sides of a rectangle are equal.
4. Which of the following is a proposition?
   (i) $4+7=12$, (ii) What are you doing?, (iii) $3^n \le 81, n \in \mathbb{N}$, (iv) Peacock is our national bird, (v) How tall this mountain is!
5. Write converse, inverse, and contrapositive for:
   (i) If $x=y$, then $x^2=y^2$.
   (ii) If a quadrilateral is a square, then it is a rectangle.
6. Construct truth tables for:
   (i) $\neg p \wedge \neg q$, (ii) $\neg(p \wedge \neg q)$, (iii) $(p \vee q) \vee \neg q$, (iv) $(\neg p \to r) \wedge (p \leftrightarrow q)$.
7. Verify tautology, contradiction, or contingency:
   (i) $(p \wedge q) \wedge \neg(p \vee q)$, (ii) $((p \vee q) \wedge \neg p) \to q$, (iii) $(p \to q) \leftrightarrow (\neg p \to q)$, (iv) $((p \to q) \wedge (q \to r)) \to (p \to r)$.
8. Show that: (i) $\neg(p \wedge q) \equiv \neg p \vee \neg q$, (ii) $\neg(p \to q) \equiv p \wedge \neg q$.
9. Prove that $q \to p \equiv \neg p \to \neg q$.
10. Show that $p \to q$ and $q \to p$ are not equivalent.
11. Show that $\neg(p \leftrightarrow q) \equiv p \leftrightarrow \neg q$.
12. Check whether $p \to (q \to p)$ is a tautology or contradiction without a truth table.
13. Using a truth table, check whether $\neg(p \vee q) \vee (\neg p \wedge q)$ and $\neg p$ are logically equivalent.
14. Prove $p \to (q \to r) \equiv (p \wedge q) \to r$ without a truth table.
15. Prove $p \to (\neg q \vee r) \equiv \neg p \vee (\neg q \vee r)$ using a truth table.
  
## EXERCISE 12.3 (Multiple Choice Questions)
  
1. A binary operation on a set $S$ is a function from:
   (1) $S \to S$ (2) $(S \times S) \to S$ (3) $S \to (S \times S)$ (4) $(S \times S) \to (S \times S)$
2. Subtraction is not a binary operation in: (1) $\mathbb{R}$ (2) $\mathbb{Z}$ (3) $\mathbb{N}$ (4) $\mathbb{Q}$
3. Which is a binary operation on $\mathbb{N}$? (1) Subtraction (2) Multiplication (3) Division (4) All the above
4. Which is not a binary operation on $\mathbb{R}$? (1) $\min(a,b)$ (2) $\max(a,b)$ (3) $a$ (4) $a^b$
5. $a * b = \frac{ab}{7}$ is not binary on: (1) $\mathbb{Q}^+$ (2) $\mathbb{Z}$ (3) $\mathbb{R}$ (4) $\mathbb{C}$
6. If $a \odot b = a + b + ab$, for what $y$ is $3 \odot (y \odot 5) = 7$?
   (1) $\frac{2}{3}$ (2) $\frac{-2}{3}$ (3) $\frac{-3}{2}$ (4) $4$
7. If $a * b = \sqrt{a^2 + b^2}$ on $\mathbb{R}$, then $*$ is:
   (1) commutative, not associative (2) associative, not commutative (3) both (4) neither
8. Which statement has truth value T?
   (1) $\sin x$ is even (2) Every square matrix is non-singular (3) Product of complex number and conjugate is purely imaginary (4) $\sqrt{5}$ is irrational
9. Which statement has truth value F?
   (1) Chennai is in India or $\sqrt{2}$ is an integer (2) Chennai is in India or $\sqrt{2}$ is irrational (3) Chennai is in China or $\sqrt{2}$ is an integer (4) Chennai is in China or $\sqrt{2}$ is irrational
10. Number of rows in a truth table with 3 simple statements: (1) 9 (2) 8 (3) 6 (4) 3
11. Inverse of $(p \vee q) \to (p \wedge q)$:
    (1) $(p \wedge q) \to (p \vee q)$ (2) $\neg(p \vee q) \to (p \wedge q)$ (3) $(\neg p \vee \neg q) \to (\neg p \wedge \neg q)$ (4) $(\neg p \wedge \neg q) \to (\neg p \vee \neg q)$
12. Contrapositive of $(p \vee q) \to r$:
    (1) $\neg r \to (\neg p \wedge \neg q)$ (2) $\neg r \to (p \vee q)$ (3) $r \to (p \wedge q)$ (4) $p \to (q \vee r)$
13. Truth values $(a,b,c,d)$ for $(p \wedge q) \vee \neg q$:
    (1) T,T,T,T (2) T,F,T,T (3) T,T,F,T (4) T,F,F,F
14. Number of 'F' outcomes in last column of $\neg(p \vee \neg q)$: (1) 1 (2) 2 (3) 3 (4) 4
15. Which is incorrect?
    (1) $\neg(p \vee q) \equiv \neg p \wedge \neg q$ (2) $\neg(p \wedge q) \equiv \neg p \vee \neg q$ (3) $\neg(p \vee q) \equiv \neg p \vee \neg q$ (4) $\neg(\neg p) \equiv p$
16. Truth values $(a,b,c,d)$ for $(p \wedge q) \to \neg p$:
    (1) T,T,T,T (2) F,T,T,T (3) F,F,T,T (4) T,T,T,F
17. Dual of $\neg(p \vee q) \vee [p \vee (p \wedge \neg r)]$:
    (1) $\neg(p \wedge q) \wedge [p \vee (p \wedge \neg r)]$ (2) $(p \wedge q) \wedge [p \wedge (p \vee \neg r)]$ (3) $\neg(p \wedge q) \wedge [p \wedge (p \wedge r)]$ (4) $\neg(p \wedge q) \wedge [p \wedge (p \vee \neg r)]$
18. $p \wedge (\neg p \vee q)$ is:
    (1) tautology (2) contradiction (3) equivalent to $p \wedge q$ (4) equivalent to $p \vee q$
19. Truth values for (a) $4+2=5 \land 6+3=9$, (b) $3+2=5 \land 6+1=7$, (c) $4+5=9 \land 1+2=4$, (d) $3+2=5 \land 4+7=11$:
    (1) F,T,F,T (2) T,F,T,F (3) T,T,F,F (4) F,F,T,T
20. Which is not true?
    (1) $\neg(\neg p) \equiv p$ (2) Last column all T is tautology (3) Last column all F is contradiction (4) $p \leftrightarrow q$ is a tautology
  
## ICT Corner
  
![ICT Corner QR Code - Q3P86](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQ6M_ZwIaKaLZSSeW6YqavyD24A_Y41mUR5Vdzjbqr4lg&s)
*ICT Corner QR Code: Q3P86*
  
Open the browser, type the URL `https://ggbm.at/dy9kwgbt` (or scan the QR code). GeoGebra workbook named **"12th Standard Mathematics Vol-2"** will open. Click on **"Discrete Mathematics"** and explore all worksheets.