---
title: "Theory of Equations"
categories:
  - theory-of-equations
weight: 3
tags:
    - quarterly
summary: "Covers polynomial equations, the Fundamental Theorem of Algebra, Vieta's formulae, and forming polynomial equations from given roots. Explores the nature of roots (imaginary, irrational, and rational), geometric applications, solving higher-degree polynomials with additional root or coefficient conditions, the Rational Root Theorem, reciprocal and reducible non-polynomial equations, and Descartes' rule of signs."
references:
  videos:
    - custom:
        title: "Quadratic equations"
        desc: "Basics of polynomial equations > Quadratic equations"
        url: "https://d1fiv8ydi7ukjo.cloudfront.net/manarkeni/video/caf20e60-392c-11ef-877f-f10c18481046.mp4"
    - custom:
        title: "Vieta's Formulae and Formation of Polynomial Equations"
        desc: "Vieta's formulae and formation of polynomial equations > Vieta's for quadratic equations > Vieta's formula for quadratic equations"
        url: "https://d1fiv8ydi7ukjo.cloudfront.net/manarkeni/video/83709a90-0d25-11ee-9f5c-71c255fde5e8.mp4"
    - custom:
        title: "Nature of roots and nature of coefficients of polynomial equations"
        desc: "Nature of roots and nature of coefficients of polynomial equations > Imaginary roots"
        url: "https://d1fiv8ydi7ukjo.cloudfront.net/manarkeni/video/aa4a8af0-204c-11ef-b514-995d3f2c9deb.mp4"
    - custom:
        title: "Nature of roots and nature of coefficients of polynomial equations – Part 1"
        desc: "Nature of roots and nature of coefficients of polynomial equations > Imaginary roots"
        url: "https://d1fiv8ydi7ukjo.cloudfront.net/manarkeni/video/d0c41710-76b7-11f0-98a3-53e07266e4b7.mp4"
    - custom:
        title: "Nature of roots and nature of coefficients of polynomial equations – Part 3"
        desc: "Nature of roots and nature of coefficients of polynomial equations > Imaginary roots"
        url: "https://d1fiv8ydi7ukjo.cloudfront.net/manarkeni/video/fe76a960-7794-11f0-be07-b7a993df5d2c.mp4"
    - custom:
        title: "Nature of roots and nature of coefficients of polynomial equations – Part 2"
        desc: "Nature of roots and nature of coefficients of polynomial equations > Irrational roots"
        url: "https://d1fiv8ydi7ukjo.cloudfront.net/manarkeni/video/492ba2c0-76b5-11f0-98a3-53e07266e4b7.mp4"
    - custom:
        title: "Application of polynomial equations in geometry"
        desc: "Application of polynomial equations in geometry"
        url: "https://d1fiv8ydi7ukjo.cloudfront.net/manarkeni/video/ec471c40-bd3e-11ef-b0f8-b59bd167d0a6.mp4"
    - custom:
        title: "Rational Root Theorem"
        desc: "Polynomials with no additional information > Rational root theorem"
        url: "https://d1fiv8ydi7ukjo.cloudfront.net/manarkeni/video/4ceee520-b5fe-11ef-ac07-7315af41c578.mp4"
    - custom:
        title: "Reciprocal Equations"
        desc: "Polynomials with no additional information > Reciprocal equations"
        url: "https://d1fiv8ydi7ukjo.cloudfront.net/manarkeni/video/5575b9fa-8b88-44fe-bf3c-016f00199227.mp4"
    - custom:
        title: "Non-polynomial Equations"
        desc: "Polynomials with no additional information > Non-polynomial equations"
        url: "https://d1fiv8ydi7ukjo.cloudfront.net/manarkeni/video/e4340871-06ae-4605-8a31-9f2a334c8db4.mp4"
    - custom:
        title: "MC20_Descarte's rule"
        desc: "Descarte's rule > State of descarte's rule > Statement of descarte's rule"
        url: "https://d1fiv8ydi7ukjo.cloudfront.net/manarkeni/video/7bc6b771-b291-4a2b-a002-06f1586cb065.mp4"
    - youtube: YICe--DHI5U
    - youtube: Iaq7z7reznM
    - youtube: Y9fwl_qocJc
    - youtube: _HFTRQRpzFM
  links:
    - "[Descartes' Rule of Signs Interactive - GeoGebra](https://www.geogebra.org/m/kps4mqwp)"
    - "[Complex Roots of a Quadratic Polynomial - GeoGebra](https://www.geogebra.org/m/ch2rngbu)"
    - "[Complex Roots of a Cubic Polynomial - GeoGebra](https://www.geogebra.org/m/tpcrxrr5)"
    - "[Interactive Polynomial & Root Graphing Calculator - Desmos](https://www.desmos.com/calculator)"
  books:
    - b1:
        title: "Precalculus 2e — Section 3.6: Zeros of Polynomial Functions"
        authors:
          - "Jay Abramson"
        publisher: "OpenStax"
        edition: "2nd Edition"
        url: "https://openstax.org/books/precalculus-2e/pages/3-6-zeros-of-polynomial-functions"
    - b2:
        title: "Algebra and Trigonometry 2e — Section 5.5: Zeros of Polynomial Functions"
        authors:
          - "Jay Abramson"
        publisher: "OpenStax"
        edition: "2nd Edition"
        url: "https://openstax.org/books/algebra-and-trigonometry-2e/pages/5-5-zeros-of-polynomial-functions"
---
# Chapter 3: Theory of Equations
  
> "It seems that if one is working from the point of view of getting beauty in one's equation, and if one has really a sound insight, one is on a sure line of progress." — **Paul Dirac**
  
![QR Code ADFU5](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQ6M_ZwIaKaLZSSeW6YqavyD24A_Y41mUR5Vdzjbqr4lg&s)
  
## 3.1 Introduction
  
![Niels Henrik Abel (1802–1829)](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQ6M_ZwIaKaLZSSeW6YqavyD24A_Y41mUR5Vdzjbqr4lg&s)
*Niels Henrik Abel (1802–1829)*
  
One of the oldest problems in mathematics is solving algebraic equations, in particular, finding the roots of polynomial equations. Starting from Sumerian and Babylonians around 2000 BC (BCE), mathematicians and philosophers of Egypt, Greece, India, Arabia, China, and almost all parts of the world attempted to solve polynomial equations.
  
Brahmagupta was the first to solve quadratic equations involving negative numbers. Ruffini claimed that there was no algebraic formula to find the solutions to fifth degree equations; finally in 1823, Norwegian mathematician Abel proved it.
  
### Learning Objectives
  
Upon completion of this chapter, students will be able to:
  
* Form polynomial equations satisfying given conditions on roots.
* Demonstrate the techniques to solve polynomial equations of higher degree.
* Solve equations of higher degree when some roots are known to be complex or surd, irrational, and rational.
* Identify and solve reciprocal equations.
* Determine the number of positive and negative roots of a polynomial equation using Descartes Rule.
  
## 3.2 Basics of Polynomial Equations
  
### 3.2.1 Different Types of Polynomial Equations
  
For any non-negative integer $n$, a polynomial of degree $n$ in one variable $x$ is:
  
$$
P(x) = a_n x^n + a_{n-1} x^{n-1} + \cdots + a_1 x + a_0, \qquad a_n \ne 0
$$
  
* If $a_n = 1$, it is called a **monic polynomial**.
* If $P(c) = 0$, then $c$ is a **zero** of $P(x)$ and a **root** or **solution** of $P(x) = 0$.
* Degree 2: **quadratic**; Degree 3: **cubic**; Degree 4: **quartic**.
  
### 3.2.2 Quadratic Equations
  
For $ax^2 + bx + c = 0$, the discriminant is $\Delta = b^2 - 4ac$ and the roots are:
  
$$
x = \frac{-b \pm \sqrt{b^2 - 4ac}}{2a}
$$
  
* $\Delta = 0 \iff$ roots are equal.
* For real $a, b, c$: $\Delta > 0 \iff$ real and distinct roots; $\Delta < 0 \iff$ no real roots.
  
## 3.3 Vieta's Formulae and Formation of Polynomial Equations
  
![QR Code HQF8L](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQ6M_ZwIaKaLZSSeW6YqavyD24A_Y41mUR5Vdzjbqr4lg&s)
  
### 3.3.1 Vieta's Formula for Quadratic Equations
  
If $\alpha, \beta$ are roots of $ax^2 + bx + c = 0$:
  
$$
\alpha + \beta = -\frac{b}{a}, \qquad \alpha\beta = \frac{c}{a}
$$
  
A quadratic equation with roots $\alpha, \beta$ is:
  
$$
x^2 - (\text{sum of roots})x + (\text{product of roots}) = 0
$$
  
### 3.3.2 (a) The Fundamental Theorem of Algebra
  
#### Theorem 3.1 (Fundamental Theorem of Algebra)
  
Every polynomial equation of degree $n \ge 1$ has at least one root in $\mathbb{C}$.
  
Consequently, a polynomial equation of degree $n$ has exactly $n$ roots in $\mathbb{C}$ when counted with their multiplicities.
  
### 3.3.2 (b) Vieta's Formula for Degree $3$ and $n > 3$
  
For a cubic equation $ax^3 + bx^2 + cx + d = 0$ with roots $\alpha, \beta, \gamma$:
  
$$
\alpha + \beta + \gamma = -\frac{b}{a}, \qquad \alpha\beta + \beta\gamma + \gamma\alpha = \frac{c}{a}, \qquad \alpha\beta\gamma = -\frac{d}{a}
$$
  
For a degree $n$ polynomial equation with roots $\alpha_1, \alpha_2, \dots, \alpha_n$:
  
$$
x^n - \left(\sum \alpha_1\right) x^{n-1} + \left(\sum \alpha_1\alpha_2\right) x^{n-2} - \cdots + (-1)^n \alpha_1\alpha_2\cdots\alpha_n = 0
$$
  
### EXERCISE 3.1
  
1. If the sides of a cubic box are increased by $1, 2, 3$ units respectively to form a cuboid, then the volume is increased by $52$ cubic units. Find the volume of the cuboid.
2. Construct a cubic equation with roots: (i) $1, 2, 3$ (ii) $1, 1, -2$ (iii) $2, \frac{1}{2}, 1$.
3. If $\alpha, \beta, \gamma$ are the roots of $x^3 + 2x^2 + 3x + 4 = 0$, form a cubic equation whose roots are: (i) $2\alpha, 2\beta, 2\gamma$ (ii) $\frac{1}{\alpha}, \frac{1}{\beta}, \frac{1}{\gamma}$ (iii) $-\alpha, -\beta, -\gamma$.
4. Solve $3x^3 - 16x^2 + 23x - 6 = 0$ if the product of two roots is $1$.
5. Find the sum of squares of roots of $2x^4 - 8x^3 + 6x^2 - 3 = 0$.
6. Solve $x^3 - 9x^2 + 14x + 24 = 0$ if two of its roots are in the ratio $3:2$.
7. If $\alpha, \beta, \gamma$ are roots of $ax^3 + bx^2 + cx + d = 0$, find $\sum \frac{\alpha}{\beta\gamma}$ in terms of the coefficients.
8. If $\alpha, \beta, \gamma, \delta$ are roots of $2x^4 + 5x^3 - 7x^2 + 8 = 0$, find a quadratic equation with integer coefficients whose roots are $\alpha+\beta+\gamma+\delta$ and $\alpha\beta\gamma\delta$.
9. If $x^2 + px + q = 0$ and $x^2 + p'x + q' = 0$ have a common root, show that it must be $\frac{pq' - p'q}{q - q'}$ or $\frac{q - q'}{p' - p}$.
10. A $12\text{ m}$ tall tree was broken into two parts. The height of the standing part was the cube root of the length of the part cut away. Formulate this into a mathematical problem.
  
## 3.4 Nature of Roots and Nature of Coefficients
  
#### Theorem 3.2 (Complex Conjugate Root Theorem)
  
If a complex number $z_0$ is a root of a polynomial equation with real coefficients, then its complex conjugate $\overline{z_0}$ is also a root.
  
#### Theorem 3.3 (Irrational/Surd Roots)
  
Let $p, q \in \mathbb{Q}$ such that $\sqrt{q}$ is irrational. If $p + \sqrt{q}$ is a root of a quadratic equation with rational coefficients, then $p - \sqrt{q}$ is also a root.
  
#### Theorem 3.4
  
Let $p, q \in \mathbb{Q}$ such that $\sqrt{p}$ and $\sqrt{q}$ are irrational and neither is a rational multiple of the other. If $\sqrt{p} + \sqrt{q}$ is a root of a polynomial equation with rational coefficients, then $\sqrt{p} - \sqrt{q},\; -\sqrt{p} + \sqrt{q},\; -\sqrt{p} - \sqrt{q}$ are also roots.
  
## 3.5 Applications of Polynomial Equations in Geometry
  
![QR Code 1QN29](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQ6M_ZwIaKaLZSSeW6YqavyD24A_Y41mUR5Vdzjbqr4lg&s)
  
#### Example 3.14
  
Prove that a line cannot intersect a circle at more than two points. Substituting $y = mx + c$ into $x^2 + y^2 = r^2$ gives the quadratic $(1 + m^2)x^2 + 2mcx + (c^2 - r^2) = 0$, which has at most two solutions.
  
### EXERCISE 3.2
  
1. If $k$ is real, discuss the nature of roots of $2x^2 + kx + k = 0$ in terms of $k$.
2. Find a polynomial equation of minimum degree with rational coefficients having $2 + \sqrt{3}\,i$ as a root.
3. Find a polynomial equation of minimum degree with rational coefficients having $2i + 3$ as a root.
4. Find a polynomial equation of minimum degree with rational coefficients having $\sqrt{5} - \sqrt{3}$ as a root.
5. Prove that a straight line and a parabola cannot intersect at more than two points.
  
## 3.6–3.7 Solving Higher Degree Polynomials with Additional Information
  
![QR Code EPBK6](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQ6M_ZwIaKaLZSSeW6YqavyD24A_Y41mUR5Vdzjbqr4lg&s)
  
* **Imaginary/Surd roots:** Pair conjugates to form real/rational quadratic factors and divide.
* **Even powers only:** Substitute $y = x^2$.
* **Zero sum of all coefficients:** $x = 1$ is a root.
* **Equal sums of coefficients of odd and even powers:** $x = -1$ is a root.
* **Roots in A.P.:** assume $\alpha - d, \alpha, \alpha + d$.
* **Roots in G.P.:** assume $\frac{\alpha}{\lambda}, \alpha, \alpha\lambda$.
* **Roots in H.P.:** reciprocals are in A.P.
* **Partly factored quartics:** $(ax+b)(cx+d)(px+q)(rx+s) + k = 0$, group pairs with identical quadratic and linear terms.
  
### EXERCISE 3.3
  
1. Solve $2x^3 - x^2 - 18x + 9 = 0$ if the sum of two of its roots vanishes.
2. Solve $9x^3 - 36x^2 + 44x - 16 = 0$ if the roots form an A.P.
3. Solve $3x^3 - 26x^2 + 52x - 24 = 0$ if the roots form a G.P.
4. Determine $k$ and solve $2x^3 - 6x^2 + 3x + k = 0$ if one root is twice the sum of the other two roots.
5. Find all zeros of $x^6 - 3x^5 - 5x^4 + 22x^3 - 39x^2 - 39x + 135$ given that $1 + 2i$ and $\sqrt{3}$ are zeros.
6. Solve: (i) $2x^3 - 9x^2 + 10x = 3$, (ii) $8x^3 - 2x^2 - 7x + 3 = 0$.
7. Solve $x^4 - 14x^2 + 45 = 0$.
  
### EXERCISE 3.4
  
1. Solve: (i) $(x-5)(x-7)(x+6)(x+4) = 504$, (ii) $(x-4)(x-7)(x-2)(x+1) = 16$.
2. Solve $(2x-1)(x+3)(x-2)(2x+3) + 20 = 0$.
  
## 3.8 Polynomial Equations with No Additional Information
  
![QR Code E5WUH](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQ6M_ZwIaKaLZSSeW6YqavyD24A_Y41mUR5Vdzjbqr4lg&s)
  
### 3.8.1 Rational Root Theorem
  
#### Theorem 3.5
  
Let $a_n x^n + \cdots + a_1 x + a_0$ ($a_n, a_0 \ne 0$) have integer coefficients. If $\frac{p}{q}$ with $\gcd(p,q)=1$ is a root, then $p \mid a_0$ and $q \mid a_n$.
  
### 3.8.2 Reciprocal Equations
  
#### Definition 3.1
  
* **Type I:** $P(x) = x^n P\!\left(\frac{1}{x}\right)$ ($a_{n-r} = a_r$).
* **Type II:** $P(x) = -x^n P\!\left(\frac{1}{x}\right)$ ($a_{n-r} = -a_r$).
  
Key facts:
  
* Odd degree Type I: $x = -1$ is a root.
* Odd degree Type II: $x = 1$ is a root.
* Even degree Type II: middle term is $0$, and both $x = 1$ and $x = -1$ are roots.
* Even degree Type I: divide by $x^{n/2}$ and substitute $y = x + \frac{1}{x}$.
  
### EXERCISE 3.5
  
1. Solve: (i) $\sin^2 x - 5\sin x + 4 = 0$, (ii) $12x^3 + 8x = 29x^2 - 4$.
2. Examine for rational roots: (i) $2x^3 - x^2 - 1 = 0$, (ii) $x^8 - 3x + 1 = 0$.
3. Solve $8x^{\frac{3}{2n}} - 8x^{-\frac{3}{2n}} = 63$.
4. Solve $2\sqrt{\frac{x}{a}} + 3\sqrt{\frac{a}{x}} = \frac{b}{a} + \frac{6a}{b}$.
5. Solve: (i) $6x^4 - 35x^3 + 62x^2 - 35x + 6 = 0$, (ii) $x^4 + 3x^3 - 3x - 1 = 0$.
6. Find all real numbers satisfying $4^x - 3(2^{x+2}) + 2^5 = 0$.
7. Solve $6x^4 - 5x^3 - 38x^2 - 5x + 6 = 0$ given that $\frac{1}{3}$ is a solution.
  
## 3.9 Descartes Rule
  
#### Theorem 3.7 (Descartes Rule)
  
If $p$ is the number of positive zeros of a real polynomial $P(x)$ and $s$ is the number of sign changes in the coefficients of $P(x)$, then $s - p$ is a non-negative even integer.
  
Similarly, the number of negative zeros is bounded by the number of sign changes in $P(-x)$, with an even difference.
  
### EXERCISE 3.6
  
1. Discuss the maximum possible number of positive and negative roots of $9x^9 - 4x^8 + 4x^7 - 3x^6 + 2x^5 + x^3 + 7x^2 + 7x + 2 = 0$.
2. Discuss the maximum possible number of positive and negative zeros of $x^2 - 5x + 6$ and $x^2 - 5x + 16$. Also draw rough sketch of the graphs.
  
![Rough sketch of the graphs of x^2 - 5x + 6 and x^2 - 5x + 16](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQ6M_ZwIaKaLZSSeW6YqavyD24A_Y41mUR5Vdzjbqr4lg&s)
  
3. Show that $x^9 - 5x^5 + 4x^4 + 2x^2 + 1 = 0$ has at least $6$ imaginary solutions.
4. Determine the number of positive and negative roots of $x^9 - 5x^8 - 14x^7 = 0$.
5. Find the exact number of real and imaginary zeros of $x^9 + 9x^7 + 7x^5 + 5x^3 + 3x$.
  
## EXERCISE 3.7 (Multiple Choice Questions)
  
![QR Code FWDV8](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQ6M_ZwIaKaLZSSeW6YqavyD24A_Y41mUR5Vdzjbqr4lg&s)
  
1. A zero of $x^3 + 64$ is: (1) $0$ (2) $4$ (3) $4i$ (4) $-4$.
2. If $f, g$ have degrees $m, n$ and $h(x) = (f \circ g)(x)$, degree of $h$ is: (1) $mn$ (2) $m+n$ (3) $m^n$ (4) $nm$.
3. A polynomial equation in $x$ of degree $n$ always has: (1) $n$ distinct roots (2) $n$ real roots (3) exactly $n$ complex roots (4) at most one root.
4. If $\alpha, \beta, \gamma$ are zeros of $x^3 + px^2 + qx + r$, then $\sum \frac{1}{\alpha}$ is: (1) $-\frac{q}{r}$ (2) $-\frac{p}{r}$ (3) $\frac{q}{r}$ (4) $-\frac{q}{p}$.
5. According to the rational root theorem, which is **not** a possible rational zero of $4x^7 + 2x^4 - 10x^3 - 5$? (1) $-1$ (2) $\frac{5}{4}$ (3) $\frac{4}{5}$ (4) $5$.
6. $x^3 - kx^2 + 9x$ has three real zeros iff: (1) $\vert k \vert \le 6$ (2) $k = 0$ (3) $\vert k \vert > 6$ (4) $\vert k \vert \ge 6$.
7. Number of real numbers in $[0, 2\pi]$ satisfying $\sin^4 x - 2\sin^2 x + 1 = 0$ is: (1) $2$ (2) $4$ (3) $1$ (4) $\infty$.
8. $x^3 + 12x^2 + 10ax + 1999$ definitely has a positive zero iff: (1) $a \ge 0$ (2) $a > 0$ (3) $a < 0$ (4) $a \le 0$.
9. The polynomial $x^3 + 2x + 3$ has: (1) one negative and two imaginary zeros (2) one positive and two imaginary zeros (3) three real zeros (4) no zeros.
10. The number of positive zeros of $\sum_{r=0}^n {}^nC_r (-1)^r x^r$ is: (1) $0$ (2) $n$ (3) $< n$ (4) $r$.
  
## ICT Corner
  
![ICT Corner QR Code FCVU6](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQ6M_ZwIaKaLZSSeW6YqavyD24A_Y41mUR5Vdzjbqr4lg&s)
  
Open the browser, type the URL `https://ggbm.at/vchq92pg` (or scan the QR code). GeoGebra workbook named **"12th Standard Mathematics"** will open. Click on **"Theory of Equations"** and select the worksheet **"Relation between roots and co-efficients"**.