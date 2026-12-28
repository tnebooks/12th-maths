---
title: "Probability Distributions"
categories:
  - probability-distributions
weight: 11
summary: "Introduces random variables and distinguishes between discrete and continuous probability distributions. Covers probability mass functions (PMF), probability density functions (PDF), cumulative distribution functions (CDF) and their conversions, mathematical expectation (mean and variance and their properties), and theoretical discrete distributions including one-point, two-point, Bernoulli, and binomial distributions."
references:
  videos:
    - custom:
        title: "Random variable"
        desc: "Random Variable"
        url: "https://d1fiv8ydi7ukjo.cloudfront.net/manarkeni/video/31b40b70-ee88-11ee-abb7-b32fb5931f95.mp4"
    - custom:
        title: "MC12_Probability mass function and cumulative distribution function"
        desc: "Types of Random Variable > Probability Mass Function"
        url: "https://d1fiv8ydi7ukjo.cloudfront.net/manarkeni/video/e963d030-a371-11f0-8cb4-3973da07baf2.mp4"
    - custom:
        title: "Cumulative Distribution Function from Probability Mass function"
        desc: "Types of Random Variable > Cumulative Distribution Function from Probability Mass function"
        url: "https://d1fiv8ydi7ukjo.cloudfront.net/manarkeni/video/0f515251-f46a-4a3a-87e8-95bcf7f6f536.mp4"
    - custom:
        title: "Probability Mass Function from Cumulative Distribution Function-I"
        desc: "Types of Random Variable > Probability Mass Function from Cumulative Distribution Function"
        url: "https://d1fiv8ydi7ukjo.cloudfront.net/manarkeni/video/807ed85a-0d1b-4c4f-92bc-2da5e5d0c512.mp4"
    - custom:
        title: "Continuous random variable"
        desc: "Types of Random Variable > Continuous random variable"
        url: "https://d1fiv8ydi7ukjo.cloudfront.net/manarkeni/video/3b190ef0-b08d-11ef-a58f-e9b73ed95bb2.mp4"
    - custom:
        title: "MC26_Probability density function and Distribution function (Cumulative distribution function)"
        desc: "Types of Random Variable > Probability density function"
        url: "https://d1fiv8ydi7ukjo.cloudfront.net/manarkeni/video/71795d4e-facc-4079-9e0a-34a80932f120.mp4"
    - custom:
        title: "MC24_Distribution function from Probability density function"
        desc: "Types of Random Variable > Distribution function from Probability density function"
        url: "https://d1fiv8ydi7ukjo.cloudfront.net/manarkeni/video/52d8db04-ff68-4dc7-9332-8b384c3b057b.mp4"
    - custom:
        title: "Probability density function from Probability distribution function"
        desc: "Types of Random Variable > Probability density function from Probability distribution function."
        url: "https://d1fiv8ydi7ukjo.cloudfront.net/manarkeni/video/3dc0af6d-903d-4800-a429-cbc7807909f4.mp4"
    - custom:
        title: "MC25_Mathematical Expectation or Mean and Variance"
        desc: "Mathematical Expectation"
        url: "https://d1fiv8ydi7ukjo.cloudfront.net/manarkeni/video/460d88e0-14f6-49cd-9484-a38cf241604d.mp4"
    - custom:
        title: "The One point distribution"
        desc: "Theoretical Distributions: Some Special Discrete Distributions > The One point distribution"
        url: "https://d1fiv8ydi7ukjo.cloudfront.net/manarkeni/video/7d05bd64-f355-406d-9cde-d91ec9897b16.mp4"
    - custom:
        title: "Bernoulli Distribution"
        desc: "Theoretical Distributions: Some Special Discrete Distributions > The Bernoulli distribution"
        url: "https://d1fiv8ydi7ukjo.cloudfront.net/manarkeni/video/5e661590-e29f-11ee-84d2-b39bfadce779.mp4"
    - custom:
        title: "Binomial Distribution"
        desc: "Theoretical Distributions: Some Special Discrete Distributions > The Binomial Distribution"
        url: "https://d1fiv8ydi7ukjo.cloudfront.net/manarkeni/video/05962430-0718-11ef-af1b-07906627d720.mp4"
    - youtube: 3v9w79NhsfI
    - youtube: QKA4HNEw3aY
    - youtube: qafPcWNUiM8
    - youtube: 3PWKQiLK41M
  links:
    - "[Seeing Theory: Probability Distributions Interactive - Brown University](https://seeing-theory.brown.edu/probability-distributions/index.html)"
    - "[Seeing Theory: Basic Probability, Expectation & Variance - Brown University](https://seeing-theory.brown.edu/basic-probability/index.html)"
    - "[Plinko Probability & Binomial Distribution Simulator - PhET](https://phet.colorado.edu/en/simulations/plinko-probability)"
    - "[Binomial Distribution Interactive Applet - GeoGebra](https://www.geogebra.org/m/n4zpkfgm)"
    - "[Probability Distributions Interactive - MIT Mathlets](https://mathlets.org/mathlets/probability-distributions/)"
  books:
    - b1:
        title: "Introductory Statistics 2e — Chapter 4: Discrete Random Variables"
        authors:
          - "Barbara Illowsky"
          - "Susan Dean"
        publisher: "OpenStax"
        edition: "2nd Edition"
        url: "https://openstax.org/books/introductory-statistics-2e/pages/4-introduction"
    - b2:
        title: "Introduction to Probability"
        authors:
          - "Charles M. Grinstead"
          - "J. Laurie Snell"
        publisher: "LibreTexts"
        url: "https://stats.libretexts.org/Bookshelves/Probability_Theory/Introductory_Probability_(Grinstead_and_Snell)"
---
# Chapter 11: Probability Distributions
  
> "Probability theory is nothing but common sense reduced to calculation" — **Laplace**
  
![QR Code VSJPTE](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQ6M_ZwIaKaLZSSeW6YqavyD24A_Y41mUR5Vdzjbqr4lg&s)
  
![Laplace (1749–1827)](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQ6M_ZwIaKaLZSSeW6YqavyD24A_Y41mUR5Vdzjbqr4lg&s)
*Laplace (1749–1827)*
  
The history of random variables and how they evolved into mapping from sample space to real numbers was a subject of interest. In 1812, Laplace published his book *Théorie analytique des probabilités* in which he laid down many fundamental results in statistics.
  
### Learning Objectives
  
Upon completion of this chapter, students will be able to:
  
* Define a random variable, discrete and continuous random variables.
* Define probability mass (density) function.
* Determine probability mass (density) function from cumulative distribution function.
* Obtain cumulative distribution function from probability mass (density) function.
* Calculate mean and variance for a random variable.
* Identify and apply Bernoulli and binomial distributions.
  
## 11.1 Introduction
  
In this chapter, we learn about a function called a **random variable** defined on the sample space of a random experiment and its probability distribution.
  
## 11.2 Random Variable
  
#### Definition 11.1
  
A **random variable** $X$ is a function defined on a sample space $S$ into the real numbers $\mathbb{R}$ such that the inverse image of points or subset or interval of $\mathbb{R}$ is an event in $S$, for which probability is assigned.
  
If $S = \{\omega_1, \omega_2, \omega_3, \dots\}$ is the sample space, then $X : S \to \mathbb{R}$, and the range set is $R_x = \{X(\omega) / \omega \in S\}$.
  
![Fig. 11.1: Mapping from sample space S to real numbers line R](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQ6M_ZwIaKaLZSSeW6YqavyD24A_Y41mUR5Vdzjbqr4lg&s)
*Fig. 11.1: A mapping $X(\cdot)$ from Sample space $S$ to Real numbers line $\mathbb{R}$*
  
#### Illustration 11.1
  
Suppose a coin is tossed once: $S = \{T, H\}$. Let $X$ be the number of heads:
$$
X(\omega) = \begin{cases} 0 & \text{for } \omega = \text{Tail} \\ 1 & \text{for } \omega = \text{Head} \end{cases}
$$
  
#### Example 11.1
  
Two coins are tossed once. If $X$ denotes the number of tails:
(i) $S = \{TT, TH, HT, HH\}$.
(ii) $X^{-1}(\{1\}) = \{TH, HT\}$.
  
![Fig. 11.2: A mapping X(.) from S to R for two coins](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQ6M_ZwIaKaLZSSeW6YqavyD24A_Y41mUR5Vdzjbqr4lg&s)
*Fig. 11.2: A mapping $X(\cdot)$ from $S$ to $\mathbb{R}$*
  
| Values of the Random Variable | $0$ | $1$ | $2$ | Total |
| :--- | :---: | :---: | :---: | :---: |
| Number of elements in inverse image | $1$ | $2$ | $1$ | $4$ |
  
#### Example 11.2
  
A pair of unbiased dice is rolled once. $X(\alpha, \beta) = \alpha + \beta$.
* Values of $X$: $2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12$.
* Inverse image of $10$: $\{(4,6), (5,5), (6,4)\}$.
  
| Values of $X$ | $2$ | $3$ | $4$ | $5$ | $6$ | $7$ | $8$ | $9$ | $10$ | $11$ | $12$ | Total |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| No. of elements in inverse image | $1$ | $2$ | $3$ | $4$ | $5$ | $6$ | $5$ | $4$ | $3$ | $2$ | $1$ | $36$ |
  
#### Example 11.3
  
An urn contains $2$ white and $3$ red balls. A sample of $3$ balls is chosen at random. $X$ denotes the number of red balls chosen.
  
![Fig. 11.3: A mapping X(.) from S to real numbers](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQ6M_ZwIaKaLZSSeW6YqavyD24A_Y41mUR5Vdzjbqr4lg&s)
*Fig. 11.3: A mapping $X(\cdot)$ from $S$ to real numbers*
  
| Values of $X$ | $1$ | $2$ | $3$ | Total |
| :--- | :---: | :---: | :---: | :---: |
| No. of elements in inverse images | $3$ | $6$ | $1$ | $10$ |
  
#### Example 11.4
  
Two balls are chosen randomly from an urn containing $6$ white and $4$ black balls. We win ₹$30$ for each black ball and lose ₹$20$ for each white ball.
  
| Values of $X$ | $60$ | $10$ | $-40$ | Total |
| :--- | :---: | :---: | :---: | :---: |
| No. of elements in inverse images | $6$ | $24$ | $15$ | $45$ |
  
### EXERCISE 11.1
  
1. Suppose $X$ is the number of tails occurred when three fair coins are tossed once simultaneously. Find the values of the random variable $X$ and number of points in its inverse images.
2. An urn contains $5$ mangoes and $4$ apples. Three fruits are taken at random. If the number of apples taken is a random variable, find the values of the random variable and number of points in its inverse images.
3. Two balls are chosen randomly from an urn containing $6$ red and $8$ black balls. We win ₹$15$ for each red ball and lose ₹$10$ for each black ball. If $X$ denotes the winning amount, find the values of $X$ and number of points in its inverse images.
4. A six-sided die is marked '2' on one face, '3' on two of its faces, and '4' on remaining three faces. The die is thrown twice. If $X$ denotes the total score in two throws, find the values of the random variable and number of points in its inverse images.
  
## 11.3 Types of Random Variable
  
### 11.3.1 Discrete Random Variables
  
#### Definition 11.2 (Discrete Random Variable)
  
A random variable $X : S \to \mathbb{R}$ is called a **discrete random variable** if the range of $X$ is countable (finite or countably infinite).
  
### 11.3.2 Probability Mass Function (pmf)
  
#### Definition 11.3
  
If $X$ is a discrete random variable with values $x_1, x_2, \dots, x_n, \dots$, then $f(x_k) = P(X = x_k)$ is called the **probability mass function** of $X$.
  
#### Theorem 11.1
  
$f(x)$ is a pmf iff: (i) $f(x_k) \ge 0$ for all $k$, and (ii) $\sum_k f(x_k) = 1$.
  
![Fig. 11.4: Probability mass function f(x) for two coins](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQ6M_ZwIaKaLZSSeW6YqavyD24A_Y41mUR5Vdzjbqr4lg&s)
*Fig. 11.4: Probability mass function of $f(x)$ (Example 11.5)*
  
![Fig. 11.5: Probability mass function f(x) for number of fours](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQ6M_ZwIaKaLZSSeW6YqavyD24A_Y41mUR5Vdzjbqr4lg&s)
*Fig. 11.5: Probability mass function of $f(x)$ (Example 11.6)*
  
### 11.3.3 Cumulative Distribution Function (cdf)
  
#### Definition 11.4
  
The **cumulative distribution function** $F(x)$ of a discrete random variable $X$ is:
$$
F(x) = P(X \le x) = \sum_{x_i \le x} f(x_i), \qquad x \in \mathbb{R}
$$
  
![Fig. 11.6: Cumulative distribution function F(x)](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQ6M_ZwIaKaLZSSeW6YqavyD24A_Y41mUR5Vdzjbqr4lg&s)
*Fig. 11.6: Cumulative distribution function $F(x)$ (Example 11.7)*
  
![Fig. 11.7: Six-sided die marked 1, 2, 3](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQ6M_ZwIaKaLZSSeW6YqavyD24A_Y41mUR5Vdzjbqr4lg&s)
*Fig. 11.7: Die marked '1' on one face, '2' on two faces, '3' on three faces (Example 11.8)*
  
![Fig. 11.8: Probability mass function](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQ6M_ZwIaKaLZSSeW6YqavyD24A_Y41mUR5Vdzjbqr4lg&s)
*Fig. 11.8: Probability mass function (Example 11.8)*
  
![Fig. 11.9: Cumulative distribution function](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQ6M_ZwIaKaLZSSeW6YqavyD24A_Y41mUR5Vdzjbqr4lg&s)
*Fig. 11.9: Cumulative distribution function (Example 11.8)*
  
### 11.3.5 Probability Mass Function from Cumulative Distribution Function
  
$$
f(x_i) = F(x_i) - F(x_{i-1}), \qquad i = 1, 2, 3, \dots
$$
  
![Fig. 11.10: Distribution function F(x), pmf f(x), and jumps](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQ6M_ZwIaKaLZSSeW6YqavyD24A_Y41mUR5Vdzjbqr4lg&s)
*Fig. 11.10: Distribution function $F(x)$, probability mass function $f(x)$, and jumps at each $x_i$ (Example 11.9)*
  
### EXERCISE 11.2
  
1. Three fair coins are tossed simultaneously. Find the probability mass function for number of heads occurred.
2. A six-sided die is marked '1' on one face, '3' on two faces, and '5' on remaining three faces. The die is thrown twice. If $X$ denotes the total score in two throws, find: (i) the pmf, (ii) the cdf, (iii) $P(4 \le X < 10)$, (iv) $P(X \ge 6)$.
3. Find the pmf and cdf of number of girl children in families with $4$ children, assuming equal probabilities for boys and girls.
4. A discrete random variable takes values $0, 1, 2$ with $f(x) = k(x^2 + 1)$ for $x=0,1,2$ and $0$ otherwise. Find: (i) $k$, (ii) cdf, (iii) $P(X \ge 1)$.
5. The cdf of a discrete random variable is $0$ ($x<-1$), $0.15$ ($-1\le x<0$), $0.35$ ($0\le x<1$), $0.60$ ($1\le x<2$), $0.85$ ($2\le x<3$), $1$ ($x\ge 3$). Find: (i) pmf, (ii) $P(X<1)$, (iii) $P(X\ge 2)$.
6. A random variable $X$ has pmf:
  
| $X$ | $1$ | $2$ | $3$ | $4$ | $5$ |
| :--- | :---: | :---: | :---: | :---: | :---: |
| $f(x)$ | $k^2$ | $2k^2$ | $3k^2$ | $2k$ | $3k$ |
  
Find: (i) $k$, (ii) $P(2 \le X < 5)$, (iii) $P(3 < X)$.
7. The cdf of a discrete random variable is $0$ ($x<0$), $\frac{1}{2}$ ($0\le x<1$), $\frac{3}{5}$ ($1\le x<2$), $\frac{4}{5}$ ($2\le x<3$), $\frac{9}{10}$ ($3\le x<4$), $1$ ($x\ge 4$). Find: (i) pmf, (ii) $P(X<3)$, (iii) $P(X\ge 2)$.
  
## 11.4 Continuous Distributions
  
#### Definition 11.5 (Continuous Random Variable)
  
$X : S \to \mathbb{R}$ taking values in a set $I \subseteq \mathbb{R}$ is a **continuous random variable** if $P(X = x) = 0$ for every $x \in I$.
  
#### Definition 11.6 (Probability Density Function)
  
A non-negative function $f(x)$ is a **pdf** if:
$$
P(a \le X \le b) = \int_a^b f(x)\,dx
$$
  
![Fig. 11.11: Area under pdf curve](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQ6M_ZwIaKaLZSSeW6YqavyD24A_Y41mUR5Vdzjbqr4lg&s)
*Fig. 11.11: $P(a \le X \le b)$ as the area under $f(x)$*
  
#### Theorem 11.2
  
$f(\cdot)$ is a pdf iff: (i) $f(x) \ge 0$ for every $x$, and (ii) $\int_{-\infty}^{\infty} f(x)\,dx = 1$.
  
#### Definition 11.7 (Cumulative Distribution Function)
  
$$
F(x) = P(X \le x) = \int_{-\infty}^x f(u)\,du, \qquad f(x) = \frac{dF(x)}{dx} = F'(x)
$$
  
![Fig. 11.12: Area = 1 under f(x) = x^2/21](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQ6M_ZwIaKaLZSSeW6YqavyD24A_Y41mUR5Vdzjbqr4lg&s)
*Fig. 11.12: Probability density function $f(x) = \frac{1}{21}x^2$ (Example 11.11)*
  
![Fig. 11.13: P(1.5 < X < 3.5)](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQ6M_ZwIaKaLZSSeW6YqavyD24A_Y41mUR5Vdzjbqr4lg&s)
*Fig. 11.13: $P(1.5 < X < 3.5) = \frac{79}{126}$*
  
![Fig. 11.14: P(X <= 2)](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQ6M_ZwIaKaLZSSeW6YqavyD24A_Y41mUR5Vdzjbqr4lg&s)
*Fig. 11.14: $P(X \le 2) = \frac{7}{63}$*
  
![Fig. 11.15: P(3 < X)](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQ6M_ZwIaKaLZSSeW6YqavyD24A_Y41mUR5Vdzjbqr4lg&s)
*Fig. 11.15: $P(3 < X) = \frac{37}{63}$*
  
![QR Code HDV57](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQ6M_ZwIaKaLZSSeW6YqavyD24A_Y41mUR5Vdzjbqr4lg&s)
  
![Fig. 11.16: Triangular pdf](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQ6M_ZwIaKaLZSSeW6YqavyD24A_Y41mUR5Vdzjbqr4lg&s)
*Fig. 11.16: Probability density function (Example 11.12)*
  
![Fig. 11.17: Distribution function F(x)](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQ6M_ZwIaKaLZSSeW6YqavyD24A_Y41mUR5Vdzjbqr4lg&s)
*Fig. 11.17: Distribution function $F(x)$ (Example 11.12)*
  
![QR Code TO5DI](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQ6M_ZwIaKaLZSSeW6YqavyD24A_Y41mUR5Vdzjbqr4lg&s)
  
### EXERCISE 11.3
  
1. If $f(x) = kxe^{-2x}$ for $x > 0$ and $0$ for $x \le 0$, find $k$.
2. If $f(x) = x$ ($0<x<1$), $2-x$ ($1\le x<2$), $0$ otherwise, find: (i) $P(0.2 \le X < 0.6)$, (ii) $P(1.2 \le X < 1.8)$, (iii) $P(0.5 \le X < 1.5)$.
3. Milk sold daily has pdf $f(x) = k$ for $200 \le x \le 600$ and $0$ otherwise. Find: (i) $k$, (ii) cdf, (iii) $P(300 < X < 500)$.
4. If $f(x) = ke^{-x/3}$ for $x > 0$ and $0$ for $x \le 0$, find: (i) $k$, (ii) cdf, (iii) $P(X<3)$, (iv) $P(5\le X)$, (v) $P(X\le 4)$.
5. If $f(x) = x+1$ ($-1\le x<0$), $-x+1$ ($0\le x<1$), $0$ otherwise, find: (i) $F(x)$, (ii) $P(-0.5 \le X \le 0.5)$.
6. If $F(x) = 0$ ($x<0$), $\frac{1}{2}(x^2+x)$ ($0\le x<1$), $1$ ($x\ge 1$), find: (i) $f(x)$, (ii) $P(0.3 \le X \le 0.6)$.
  
## 11.5 Mathematical Expectation
  
### 11.5.1 Mean
  
$$
\mu = E(X) = \begin{cases} \sum_x x f(x) & \text{if } X \text{ is discrete} \\ \int_{-\infty}^\infty x f(x)\,dx & \text{if } X \text{ is continuous} \end{cases}
$$
  
### 11.5.2 Variance
  
$$
\sigma^2 = V(X) = E(X - \mu)^2 = E(X^2) - (E(X))^2
$$
  
### 11.5.3 Properties
  
* $E(aX + b) = aE(X) + b$
* $\operatorname{Var}(aX + b) = a^2\operatorname{Var}(X)$
  
![Fig. 11.18: Different variance with same mean](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQ6M_ZwIaKaLZSSeW6YqavyD24A_Y41mUR5Vdzjbqr4lg&s)
*Fig. 11.18: Different variance with same mean*
  
### EXERCISE 11.4
  
1. Find the mean and variance for:
   * (i) $f(x) = \frac{1}{10}$ ($x=2,5$), $\frac{1}{5}$ ($x=0,1,3,4$)
   * (ii) $f(x) = \frac{4-x}{6}$ ($x=1,2,3$)
   * (iii) $f(x) = 2(x-1)$ ($1<x<2$), $0$ otherwise
   * (iv) $f(x) = \frac{1}{2}e^{-x/2}$ ($x>0$), $0$ otherwise
2. Two balls are drawn without replacement from an urn with $4$ red and $3$ black balls. Let $X$ be the number of red balls. Find the pmf and mean.
3. If $E(X+3)=10$ and $E(X+3)^2=116$, find $\mu$ and $\sigma^2$.
4. Four fair coins are tossed once. Find pmf, mean, and variance for number of heads.
5. Waiting time $X$ has pdf $f(x) = \frac{1}{30}$ ($0<x<30$), $0$ elsewhere. Obtain and interpret $E(X)$.
6. Failure time has pdf $f(x) = 3e^{-3x}$ ($x>0$), $0$ elsewhere. Find expected life.
7. Find mean and variance for $f(x) = 16xe^{-4x}$ ($x>0$), $0$ ($x\le 0$).
  
## 11.6 Theoretical Distributions: Some Special Discrete Distributions
  
* **One point distribution:** $P(X=x_0)=1$; $\mu = x_0, \; \sigma^2 = 0$.
* **Two point distribution:** $f(x)=p$ ($x=x_1$), $q=1-p$ ($x=x_2$); $\mu = px_1+qx_2, \; \sigma^2 = pq(x_2-x_1)^2$.
* **Bernoulli distribution** $X \sim \operatorname{Ber}(p)$:
  $$
  f(x) = p^x(1-p)^{1-x}, \quad x=0,1; \qquad \mu = p, \quad \sigma^2 = pq
  $$
  
![Jacob Bernoulli (1654–1705)](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQ6M_ZwIaKaLZSSeW6YqavyD24A_Y41mUR5Vdzjbqr4lg&s)
*Jacob Bernoulli (1654–1705)*
  
* **Binomial distribution** $X \sim B(n, p)$:
  $$
  f(x) = \binom{n}{x}p^x(1-p)^{n-x}, \quad x=0,1,\dots,n; \qquad \mu = np, \quad \sigma^2 = npq
  $$
  
![QR Code 01656](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQ6M_ZwIaKaLZSSeW6YqavyD24A_Y41mUR5Vdzjbqr4lg&s)
  
### EXERCISE 11.5
  
1. Compute $P(X=k)$ for $B(n,p)$: (i) $n=6, p=\frac{1}{3}, k=3$, (ii) $n=10, p=\frac{1}{5}, k=4$, (iii) $n=9, p=\frac{1}{2}, k=7$.
2. Mr. Q hits a target with $p=\frac{1}{4}$ in $10$ trials. Find probability of: (i) exactly $4$ hits, (ii) at least one hit.
3. Find mean and variance: (i) fair coin tossed $100$ times ($X=$ heads), (ii) fair die tossed $240$ times ($X=$ fours).
4. Survival probability of a component is $\frac{3}{4}$. Find probability that exactly $3$ of $5$ survive.
5. Defective rate is $5\%$. From $10$ items, find probability of: (i) at least one defective, (ii) exactly two defective.
6. Fluorescent light useful life $\ge 600$ hrs has $p=0.9$. Among $12$ lights, find probability of: (i) exactly $10$, (ii) at least $11$, (iii) at least $2$ failing before $600$ hrs.
7. Mean and standard deviation of binomial $X$ are $6$ and $2$. Find: (i) pmf, (ii) $P(X=3)$, (iii) $P(X\ge 2)$.
8. If $X\sim B(6,p)$ and $4P(X=4)=P(X=2)$, find distribution, mean, and SD.
9. In $5$ independent binomial trials, $P(X=1)=0.4096$ and $P(X=2)=0.2048$. Find mean and variance.
  
## EXERCISE 11.6 (Multiple Choice Questions)
  
![QR Code WLIQ7](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQ6M_ZwIaKaLZSSeW6YqavyD24A_Y41mUR5Vdzjbqr4lg&s)
  
1. For $f(x) = \frac{2}{x^3}$ ($x\ge 1$): (1) both mean and variance exist (2) mean exists, variance does not (3) neither exists (4) variance exists, mean does not.
2. Rod of length $2l$ broken at random; $f(x) = \frac{1}{l}$ ($0<x<l$). Mean and variance: (1) $\frac{l}{2}, \frac{l^2}{3}$ (2) $\frac{l}{2}, \frac{l^2}{6}$ (3) $l, \frac{l^2}{12}$ (4) $\frac{l}{2}, \frac{l^2}{12}$.
3. Die game: win ₹$36$ on $6$, else lose ₹$k^2$. Expected win: (1) $\frac{19}{6}$ (2) $-\frac{19}{6}$ (3) $\frac{3}{2}$ (4) $-\frac{3}{2}$.
4. 6-sided and 4-sided die rolled; $X=$ sum. Elements in $X^{-1}(7)$: (1) $1$ (2) $2$ (3) $3$ (4) $4$.
5. Binomial with $n=25, p=0.8$. Standard deviation: (1) $6$ (2) $4$ (3) $3$ (4) $2$.
6. Difference between heads and tails in $n$ tosses: (1) $i+2n$ (2) $2i-n$ (3) $n-i$ (4) $2i+2n$.
7. If $f(x) = \frac{1}{12}$ on $(a,b)$ is a pdf, $(a,b)$ cannot be: (1) $0,12$ (2) $5,17$ (3) $7,19$ (4) $16,24$.
8. Four buses carry $42, 36, 34, 48$ students ($160$ total). $E(X)$ and $E(Y)$: (1) $50,40$ (2) $40,50$ (3) $40.75,40$ (4) $41,41$.
9. Two independent coins with $p_1=0.6, p_2=0.5$. $E(X)$: (1) $0.11$ (2) $1.1$ (3) $11$ (4) $1$.
10. MCQ exam with $5$ questions, $3$ choices each. Probability of $\ge 4$ correct by guessing: (1) $\frac{11}{243}$ (2) $\frac{10}{243}$ (3) $\frac{1}{243}$ (4) $\frac{5}{243}$.
11. If $P(X=0)=1-P(X=1)$ and $E(X)=3\operatorname{Var}(X)$, then $P(X=0)$: (1) $\frac{2}{3}$ (2) $\frac{2}{5}$ (3) $\frac{1}{5}$ (4) $\frac{1}{3}$.
12. Binomial with $\mu=6, \sigma^2=2.4$. $P(X=5)$: (1) $\binom{10}{5}(\frac{3}{5})^6(\frac{2}{5})^4$ (2) $\binom{10}{5}(\frac{3}{5})^4(\frac{2}{5})^6$ (3) $\binom{10}{5}(\frac{3}{5})^{10}$ (4) $\binom{10}{5}(\frac{3}{5})^5(\frac{2}{5})^5$.
13. $f(x)=ax+b$ ($0<x<1$), $E(X)=\frac{7}{12}$. $(a,b)=$ (1) $1, \frac{1}{2}$ (2) $\frac{1}{2}, 1$ (3) $2, 1$ (4) $1, 2$.
14. $X\in\{0,1,2\}$, $P(X=i)=kP(X=i-1)$, $P(X=0)=\frac{1}{7}$. Then $k=$ (1) $1$ (2) $2$ (3) $3$ (4) $4$.
15. Which is discrete? I. Cars crossing signal, II. Customers in queue, III. Call duration: (1) I and II (2) II only (3) III only (4) II and III.
16. If $f(x)=2x$ ($0\le x\le a$) is a pdf, $a=$ (1) $1$ (2) $2$ (3) $3$ (4) $4$.
17. PMF on $\{-2,-1,0,1,2\}$ with probs $\{k,2k,3k,4k,5k\}$. $E(X)=$ (1) $\frac{1}{15}$ (2) $\frac{1}{10}$ (3) $\frac{1}{3}$ (4) $\frac{2}{3}$.
18. Bernoulli with $\mu=0.4$. $\operatorname{Var}(2X-3)=$ (1) $0.24$ (2) $0.48$ (3) $0.6$ (4) $0.96$.
19. In $6$ binomial trials, $9P(X=4)=P(X=2)$. Then $p=$ (1) $0.125$ (2) $0.25$ (3) $0.375$ (4) $0.75$.
20. Salesperson sells to $1$ in $20$ customers. Probability of selling to exactly $2$ of next $3$: (1) $\frac{57}{20^3}$ (2) $\frac{57}{20^2}$ (3) $\frac{19^3}{20^3}$ (4) $\frac{57}{20}$.
  
## ICT Corner
  
![QR Code N6CFW](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQ6M_ZwIaKaLZSSeW6YqavyD24A_Y41mUR5Vdzjbqr4lg&s)
  
Open the browser, type the URL `https://ggbm.at/dy9kwgbt` (or scan the QR code). GeoGebra workbook named **"12th Standard Mathematics Vol-2"** will open. Click on **"Probability Distributions"** and explore all worksheets.