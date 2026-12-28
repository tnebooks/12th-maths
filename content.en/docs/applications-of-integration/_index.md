---
title: "Applications of Integration"
categories:
  - applications-of-integration
weight: 9
tags:
    - mid-term-2
summary: "Introduces definite integrals as limits of Riemann sums and applies the First and Second Fundamental Theorems of Integral Calculus and properties of definite integrals. Covers Bernoulli's integration formula, improper integrals, reduction formulae, the Gamma integral, evaluating bounded plane areas between curves and coordinate axes, and computing volumes of solids of revolution."
references:
  videos:
    - custom:
        title: "Functions and their anti-derivative formulae"
        desc: "Introduction > Some functions and its anti-derivatives Formulae"
        url: "https://d1fiv8ydi7ukjo.cloudfront.net/manarkeni/video/f0212d00-9796-11f0-96ff-d5697a4e1983.mp4"
    - custom:
        title: "Definite Integral as The Limit of A Sum"
        desc: "Definite Integral as the Limit of a Sum > Riemann Integral"
        url: "https://d1fiv8ydi7ukjo.cloudfront.net/manarkeni/video/bc094490-e3af-11ee-9770-7f283160cdd7.mp4"
    - custom:
        title: "Definite Integral as The Limit of A Sum 2"
        desc: "Definite Integral as the Limit of a Sum > Riemann Integral"
        url: "https://d1fiv8ydi7ukjo.cloudfront.net/manarkeni/video/c367cb60-e3b1-11ee-9770-7f283160cdd7.mp4"
    - custom:
        title: "Fundamentals theorem of Integral calculus and their applications - Part 1"
        desc: "Fundamental Theorems of Integral Calculus and their Applications > First Fundamental Theorem of Integral Calculus"
        url: "https://d1fiv8ydi7ukjo.cloudfront.net/manarkeni/video/b0598520-ecfa-11ee-8e0c-3743fa8d2a87.mp4"
    - custom:
        title: "Fundamental theorems of Integral Calculus and their applications - Part II"
        desc: "Fundamental Theorems of Integral Calculus and their Applications > First Fundamental Theorem of Integral Calculus"
        url: "https://d1fiv8ydi7ukjo.cloudfront.net/manarkeni/video/aefe3fd0-f74b-11ee-92f4-a3bba96d2d9c.mp4"
    - custom:
        title: "Bernoulli’s Formula"
        desc: "Bernoulli’s Formula"
        url: "https://d1fiv8ydi7ukjo.cloudfront.net/manarkeni/video/e046b53f-3ab0-478b-b5e5-dcfbb94cc1ed.mp4"
    - custom:
        title: "Reduction Formulae"
        desc: "Reduction Formulae"
        url: "https://d1fiv8ydi7ukjo.cloudfront.net/manarkeni/video/fdd39333-49a1-4be5-b6e3-42e046b6f1f3.mp4"
    - custom:
        title: "Gamma Integral"
        desc: "Gamma Integral"
        url: "https://d1fiv8ydi7ukjo.cloudfront.net/manarkeni/video/0c3ccf05-bf54-4158-9023-f63922aff03b.mp4"
    - custom:
        title: "Area of the region bounded between two curves- Part 1"
        desc: "Evaluation of a Bounded Plane Area by Integration > Area of the region bounded between two curves > Area of the region bounded by two curves f(x), g(x), x=a, x=b"
        url: "https://d1fiv8ydi7ukjo.cloudfront.net/manarkeni/video/486dcb60-7206-11ef-b302-43d30d727a01.mp4"
    - custom:
        title: "Area of the region bounded between two curves- Part 2"
        desc: "Evaluation of a Bounded Plane Area by Integration > Area of the region bounded between two curves > Area of the region bounded by two curves f(y), g(y), y=c, y=d"
        url: "https://d1fiv8ydi7ukjo.cloudfront.net/manarkeni/video/2a155fc0-782d-11ef-b2d3-6982263e9345.mp4"
    - custom:
        title: "Volume of a solid obtained by revolving area about an axis"
        desc: "Volume of a solid obtained by revolving area about an axis"
        url: "https://d1fiv8ydi7ukjo.cloudfront.net/manarkeni/video/96243c42-4e72-4228-b3ad-962a855284a4.mp4"
    - youtube: rfG8ce4nNh0
    - youtube: YTKQswb60Pw
    - youtube: kgg5Rspf1Js
    - youtube: SAHSVg7Jw_A
  links:
    - "[Riemann Sums Interactive Applet - MIT Mathlets](https://mathlets.org/mathlets/riemann-sums/)"
    - "[Riemann Sums Interactive Visualizer - GeoGebra](https://www.geogebra.org/m/cwwrfrap)"
    - "[Solids of Revolution 3D Visualizer - GeoGebra](https://www.geogebra.org/m/zqnc8csy)"
    - "[Understanding Volume Generation by Revolution - GeoGebra](https://www.geogebra.org/m/nrc6pzme)"
    - "[Calculus Grapher Integral Accumulation - PhET](https://phet.colorado.edu/en/simulations/calculus-grapher)"
  books:
    - b1:
        title: "Calculus Volume 2 — Chapter 2: Applications of Integration"
        authors:
          - "Gilbert Strang"
          - "Edwin \"Jed\" Herman"
        publisher: "OpenStax"
        url: "https://openstax.org/books/calculus-volume-2/pages/2-introduction"
    - b2:
        title: "CLP-2 Integral Calculus"
        authors:
          - "Joel Feldman"
          - "Andrew Rechnitzer"
          - "Elyse Yeager"
        publisher: "University of British Columbia"
        url: "https://personal.math.ubc.ca/~CLP/CLP2/clp_2_ic.html"
---
# Chapter 9: Applications of Integration
  
> "Give me a place to stand and I will move the earth." — **Archimedes**
  
## 9.1 Introduction
  
One of the earliest mathematicians who made wonderful discoveries to compute the areas and volumes of geometrical objects was Archimedes of Syracuse ($288\text{ BC} - 212\text{ BC}$). Archimedes proved that the area enclosed by a parabola and a straight line is $\frac{4}{3}$ times the area of an inscribed triangle (see Fig. 9.1).
  
![Archimedes of Syracuse](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQ6M_ZwIaKaLZSSeW6YqavyD24A_Y41mUR5Vdzjbqr4lg&s)
  
![Fig. 9.1](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQ6M_ZwIaKaLZSSeW6YqavyD24A_Y41mUR5Vdzjbqr4lg&s)
*Fig. 9.1*
  
He obtained the area by segmenting it into infinitely many elementary areas and then finding their sum. This limiting concept is inbuilt in the definition of the definite integral, which we develop here and apply to finding areas and volumes of certain geometrical shapes.
  
### Learning Objectives
  
Upon completion of this chapter, students will be able to:
  
* Define a definite integral as the limit of a sum.
* Demonstrate a definite integral geometrically.
* Use the fundamental theorems of integral calculus.
* Evaluate definite integrals by evaluating anti-derivatives.
* Establish some properties of definite integrals.
* Identify improper integrals and use the gamma integral.
* Use reduction formulae.
* Apply definite integrals to evaluate the area of a plane region.
* Apply definite integrals to evaluate the volume of a solid of revolution.
  
### Recall: Indefinite Integrals (Anti-derivatives)
  
If a function $F(x)$ can be found such that $\frac{d}{dx}F(x) = f(x)$, then the function $F(x)$ is called an anti-derivative of $f(x)$. It is not unique, because for any arbitrary constant $C$, we get $\frac{d}{dx}[F(x) + C] = \frac{d}{dx}[F(x)] = f(x)$. All anti-derivatives of $f(x)$ differ by a constant only. The anti-derivative of $f(x)$ is usually called the indefinite integral of $f(x)$ with respect to $x$ and is denoted by $\int f(x)\,dx$.
  
**Linear property:** $\int [\alpha f(x) + \beta g(x)]\,dx = \alpha \int f(x)\,dx + \beta \int g(x)\,dx$, where $\alpha$ and $\beta$ are constants.
  
| Function $f(x)$ | Indefinite Integral $\int f(x)\,dx$ |
| :--- | :--- |
| $K$, a constant | $Kx + C$ |
| $(ax+b)^n$, where $a \ne 0$ and $b$ are constants; $n \ne -1$ | $\frac{1}{a}\left[\frac{(ax+b)^{n+1}}{n+1}\right] + C$ |
| $\frac{1}{ax+b}$, where $a \ne 0$ and $b$ are constants | $\frac{1}{a}\log_e\vert{}ax+b\vert{} + C$ |
| $e^{ax}$, where $a$ is a non-zero constant | $\frac{e^{ax}}{a} + C$ |
| $\sin(ax+b)$, where $a \ne 0$ and $b$ are constants | $-\frac{\cos(ax+b)}{a} + C$ |
| $\cos(ax+b)$, where $a \ne 0$ and $b$ are constants | $\frac{\sin(ax+b)}{a} + C$ |
| $\tan(ax+b)$, where $a \ne 0$ and $b$ are constants | $\frac{1}{a}\log\vert{}\sec(ax+b)\vert{} + C$ |
| $\cot(ax+b)$, where $a \ne 0$ and $b$ are constants | $\frac{1}{a}\log\vert{}\sin(ax+b)\vert{} + C$ |
| $\sec(ax+b)$, where $a \ne 0$ and $b$ are constants | $\frac{1}{a}\log\vert{}\sec(ax+b) + \tan(ax+b)\vert{} + C$ |
| $\operatorname{cosec}(ax+b)$, where $a \ne 0$ and $b$ are constants | $-\frac{1}{a}\log\vert{}\operatorname{cosec}(ax+b) - \cot(ax+b)\vert{} + C$ |
| $\frac{1}{a^2+x^2}$, where $a \ne 0$ is a constant | $\frac{1}{a}\tan^{-1}\left(\frac{x}{a}\right) + C$ |
| $\frac{1}{a^2-x^2}$, where $a \ne 0$ is a constant | $\frac{1}{2a}\log_e\left\vert{}\frac{a+x}{a-x}\right\vert{} + C$ |
| $\frac{1}{x^2-a^2}$, where $a \ne 0$ is a constant | $\frac{1}{2a}\log_e\left\vert{}\frac{x-a}{x+a}\right\vert{} + C$ |
| $\frac{1}{\sqrt{a^2+x^2}}$ | $\log_e\left\vert{}x + \sqrt{a^2+x^2}\right\vert{} + C$ |
| $\frac{1}{\sqrt{a^2-x^2}}$, where $a \ne 0$ is a constant | $\sin^{-1}\left(\frac{x}{a}\right) + C$ |
| $\frac{1}{\sqrt{x^2-a^2}}$ | $\log_e\left\vert{}x + \sqrt{x^2-a^2}\right\vert{} + C$ |
| $\sqrt{a^2+x^2}$, where $a$ is a constant | $\frac{x\sqrt{a^2+x^2}}{2} + \frac{a^2}{2}\log_e\left\vert{}x + \sqrt{a^2+x^2}\right\vert{} + C$ |
| $\sqrt{a^2-x^2}$, where $a$ is a constant | $\frac{x\sqrt{a^2-x^2}}{2} + \frac{a^2}{2}\sin^{-1}\left(\frac{x}{a}\right) + C$ |
| $\sqrt{x^2-a^2}$, where $a$ is a constant | $\frac{x\sqrt{x^2-a^2}}{2} - \frac{a^2}{2}\log_e\left\vert{}x + \sqrt{x^2-a^2}\right\vert{} + C$ |
  
## 9.2 Definite Integral as the Limit of a Sum
  
### 9.2.1 Riemann Integral
  
Consider a real-valued, bounded function $f(x)$ defined on the closed and bounded interval $[a, b]$, $a < b$. The function $f(x)$ need not have the same sign on $[a, b]$. See Fig. 9.2. Partition the interval $[a, b]$ into $n$ subintervals $[x_0, x_1], [x_1, x_2], \dots, [x_{n-1}, x_n]$ such that:
  
$$a = x_0 < x_1 < x_2 < \dots < x_{n-1} < x_n = b$$
  
![Fig. 9.2](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQ6M_ZwIaKaLZSSeW6YqavyD24A_Y41mUR5Vdzjbqr4lg&s)
*Fig. 9.2*
  
In each subinterval $[x_{i-1}, x_i]$, $i = 1, 2, \dots, n$, choose a real number $\xi_i$ arbitrarily such that $x_{i-1} \le \xi_i \le x_i$. Consider the sum:
  
$$\sum_{i=1}^{n} f(\xi_i)(x_i - x_{i-1}) = f(\xi_1)(x_1 - x_0) + f(\xi_2)(x_2 - x_1) + \dots + f(\xi_n)(x_n - x_{n-1}) \tag{1}$$
  
The sum in (1) is called a **Riemann sum** of $f(x)$. If, under the limiting process $n \to \infty$ and $\max(x_i - x_{i-1}) \to 0$, the sum tends to a finite value $A$, then $A$ is called the **definite integral** (or Riemann integral) of $f(x)$ with respect to $x$ on $[a, b]$ and is denoted by $\int_a^b f(x)\,dx$. If $a = b$, then $\int_a^a f(x)\,dx = 0$.
  
* **Left-end rule** ($\xi_i = x_{i-1}$):
$$\int_a^b f(x)\,dx = \lim_{n \to \infty \text{ and } \max(x_i - x_{i-1}) \to 0} \sum_{i=1}^{n} f(x_{i-1})(x_i - x_{i-1}) \tag{2}$$
  
* **Right-end rule** ($\xi_i = x_i$):
$$\int_a^b f(x)\,dx = \lim_{n \to \infty \text{ and } \max(x_i - x_{i-1}) \to 0} \sum_{i=1}^{n} f(x_i)(x_i - x_{i-1}) \tag{3}$$
  
* **Mid-point rule** ($\xi_i = \frac{x_{i-1} + x_i}{2}$):
$$\int_a^b f(x)\,dx = \lim_{n \to \infty \text{ and } \max(x_i - x_{i-1}) \to 0} \sum_{i=1}^{n} f\left(\frac{x_{i-1} + x_i}{2}\right)(x_i - x_{i-1}) \tag{4}$$
  
**Remarks:**
1. If $f(x) \ge 0$ for all $x \in [a, b]$, then $\int_a^b f(x)\,dx$ equals the geometric area bounded by $y = f(x)$, the $x$-axis, $x = a$, and $x = b$. See Fig. 9.3.
  
![Fig. 9.3](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQ6M_ZwIaKaLZSSeW6YqavyD24A_Y41mUR5Vdzjbqr4lg&s)
*Fig. 9.3*
  
2. If $f(x) \le 0$ for all $x \in [a, b]$, then $\int_a^b f(x)\,dx$ equals the negative of the geometric area. The geometric area is $\left\vert{}\int_a^b f(x)\,dx\right\vert{}$. See Fig. 9.4.
  
![Fig. 9.4](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQ6M_ZwIaKaLZSSeW6YqavyD24A_Y41mUR5Vdzjbqr4lg&s)
*Fig. 9.4*
  
3. If $f(x)$ takes both positive and negative values on $[a, b]$, divide $[a, b]$ into subintervals where $f(x)$ keeps constant sign. The geometric area is $\left\vert{}\int_a^{c_1} f(x)\,dx\right\vert{} + \left\vert{}\int_{c_1}^{c_2} f(x)\,dx\right\vert{} + \dots + \left\vert{}\int_{c_k}^b f(x)\,dx\right\vert{}$. See Fig. 9.5.
  
![Fig. 9.5](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQ6M_ZwIaKaLZSSeW6YqavyD24A_Y41mUR5Vdzjbqr4lg&s)
*Fig. 9.5*
  
#### Example 9.1
Estimate $\int_0^{0.5} x^2\,dx$ using Riemann sums with 5 equal subintervals applying (i) left-end rule, (ii) right-end rule, (iii) mid-point rule.
  
**Solution:**
$a = 0, b = 0.5, n = 5, f(x) = x^2$. Width $h = \Delta x = \frac{0.5 - 0}{5} = 0.1$.
Partition points: $x_0 = 0, x_1 = 0.1, x_2 = 0.2, x_3 = 0.3, x_4 = 0.4, x_5 = 0.5$.
  
(i) Left-end rule:
$$S = [f(0) + f(0.1) + f(0.2) + f(0.3) + f(0.4)](0.1) = [0.00 + 0.01 + 0.04 + 0.09 + 0.16](0.1) = 0.03$$
  
(ii) Right-end rule:
$$S = [f(0.1) + f(0.2) + f(0.3) + f(0.4) + f(0.5)](0.1) = [0.01 + 0.04 + 0.09 + 0.16 + 0.25](0.1) = 0.055$$
  
(iii) Mid-point rule:
$$S = [f(0.05) + f(0.15) + f(0.25) + f(0.35) + f(0.45)](0.1) = [0.0025 + 0.0225 + 0.0625 + 0.1225 + 0.2025](0.1) = 0.04125$$
  
### EXERCISE 9.1
  
1. Find an approximate value of $\int_1^{1.5} x\,dx$ by applying the left-end rule with the partition $\{1.1, 1.2, 1.3, 1.4, 1.5\}$.
2. Find an approximate value of $\int_1^{1.5} x^2\,dx$ by applying the right-end rule with the partition $\{1.1, 1.2, 1.3, 1.4, 1.5\}$.
3. Find an approximate value of $\int_1^{1.5} (2-x)\,dx$ by applying the mid-point rule with the partition $\{1.1, 1.2, 1.3, 1.4, 1.5\}$.
  
### 9.2.2 Limit Formula to Evaluate $\int_a^b f(x)\,dx$
  
$$\int_a^b f(x)\,dx = \lim_{n \to \infty} \frac{b-a}{n} \sum_{r=1}^{n} f\left(a + (b-a)\frac{r}{n}\right) = \lim_{n \to \infty} \frac{b-a}{n} \sum_{r=0}^{n} f\left(a + (b-a)\frac{r}{n}\right)$$
  
If $a = 0$ and $b = 1$:
  
$$\int_0^1 f(x)\,dx = \lim_{n \to \infty} \frac{1}{n} \sum_{r=0}^{n} f\left(\frac{r}{n}\right) = \lim_{n \to \infty} \frac{1}{n} \sum_{r=1}^{n} f\left(\frac{r}{n}\right)$$
  
* **Example 9.2:** $\int_0^1 x\,dx = \lim_{n\to\infty} \frac{1}{n^2}\frac{n(n+1)}{2} = \frac{1}{2}$.
* **Example 9.3:** $\int_0^1 x^3\,dx = \lim_{n\to\infty} \frac{1}{n^4}\frac{n^2(n+1)^2}{4} = \frac{1}{4}$.
* **Example 9.4:** $\int_1^4 (2x^2+3)\,dx = \lim_{n\to\infty} \frac{3}{n}\sum_{r=1}^n \left(5 + \frac{18r^2}{n^2} + \frac{12r}{n}\right) = 15 + 18 + 18 = 51$.
  
### EXERCISE 9.2
  
1. Evaluate the following integrals as the limits of sums:
   (i) $\int_0^1 (5x+4)\,dx$
   (ii) $\int_1^2 (4x^2-1)\,dx$
  
## 9.3 Fundamental Theorems of Integral Calculus and their Applications
  
### Theorem 9.1 (First Fundamental Theorem of Integral Calculus)
If $f(x)$ is a continuous function defined on a closed interval $[a, b]$ and $F(x) = \int_a^x f(u)\,du$, $a < x < b$, then $\frac{d}{dx}F(x) = f(x)$.
  
### Theorem 9.2 (Second Fundamental Theorem of Integral Calculus)
If $f(x)$ is a continuous function defined on a closed interval $[a, b]$ and $F(x)$ is an anti-derivative of $f(x)$, then $\int_a^b f(x)\,dx = F(b) - F(a) = [F(x)]_a^b$.
  
### Properties of Definite Integrals
  
1. $\int_a^b f(x)\,dx = \int_a^b f(u)\,du$
2. $\int_a^b f(x)\,dx = -\int_b^a f(x)\,dx$
3. $\int_a^b f(x)\,dx = \int_a^c f(x)\,dx + \int_c^b f(x)\,dx$, $a < c < b$
4. $\int_a^b [\alpha f(x) + \beta g(x)]\,dx = \alpha \int_a^b f(x)\,dx + \beta \int_a^b g(x)\,dx$
5. If $x = g(u)$ with $g(c) = a, g(d) = b$: $\int_a^b f(x)\,dx = \int_c^d f(g(u))\frac{dg(u)}{du}\,du$
6. $\int_a^b f(x)\,dx = \int_a^b f(a+b-x)\,dx$ (Special case: $\int_0^a f(x)\,dx = \int_0^a f(a-x)\,dx$)
7. $\int_0^{2a} f(x)\,dx = \int_0^a [f(x) + f(2a-x)]\,dx$
8. If $f(x)$ is even ($f(-x) = f(x)$): $\int_{-a}^a f(x)\,dx = 2\int_0^a f(x)\,dx$
9. If $f(x)$ is odd ($f(-x) = -f(x)$): $\int_{-a}^a f(x)\,dx = 0$
10. If $f(2a-x) = f(x)$: $\int_0^{2a} f(x)\,dx = 2\int_0^a f(x)\,dx$
11. If $f(2a-x) = -f(x)$: $\int_0^{2a} f(x)\,dx = 0$
12. If $f(a-x) = f(x)$: $\int_0^a x f(x)\,dx = \frac{a}{2}\int_0^a f(x)\,dx$
  
#### Example 9.14
Evaluate $\int_0^{1.5} [x^2]\,dx$, where $[x]$ is the greatest integer function.
  
![Fig. 9.6](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQ6M_ZwIaKaLZSSeW6YqavyD24A_Y41mUR5Vdzjbqr4lg&s)
*Fig. 9.6*
  
**Solution:**
$$\int_0^{1.5} [x^2]\,dx = \int_0^1 0\,dx + \int_1^{\sqrt{2}} 1\,dx + \int_{\sqrt{2}}^{1.5} 2\,dx = (\sqrt{2}-1) + (3-2\sqrt{2}) = 2 - \sqrt{2}$$
  
#### Example 9.15
Evaluate $\int_{-4}^4 \vert{}x+3\vert{}\,dx$.
  
![Fig. 9.7](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQ6M_ZwIaKaLZSSeW6YqavyD24A_Y41mUR5Vdzjbqr4lg&s)
*Fig. 9.7*
  
**Solution:**
$$\int_{-4}^4 \vert{}x+3\vert{}\,dx = \int_{-4}^{-3} (-x-3)\,dx + \int_{-3}^4 (x+3)\,dx = \frac{9}{2} - 4 + 20 + \frac{9}{2} = 25$$
  
### EXERCISE 9.3
  
1. Evaluate the following definite integrals:
   (i) $\int_3^4 \frac{dx}{x^2-4}$  (ii) $\int_{-1}^1 \frac{dx}{x^2+2x+5}$  (iii) $\int_0^1 \sqrt{\frac{1-x}{1+x}}\,dx$
   (iv) $\int_0^{\pi/2} e^x \left(\frac{1+\sin x}{1+\cos x}\right)\,dx$  (v) $\int_0^{\pi/2} \sqrt{\cos\theta}\sin^3\theta\,d\theta$  (vi) $\int_0^1 \frac{1-x^2}{(1+x^2)^2}\,dx$
  
2. Evaluate the following integrals using properties of integration:
   (i) $\int_{-5}^5 x\cos\left(\frac{e^x-1}{e^x+1}\right)\,dx$  (ii) $\int_{-\pi/2}^{\pi/2} (x^5 + x\cos x + \tan^3 x + 1)\,dx$
   (iii) $\int_{-\pi/4}^{\pi/4} \sin^2 x\,dx$  (iv) $\int_0^{2\pi} x\log\left(\frac{3+\cos x}{3-\cos x}\right)\,dx$
   (v) $\int_0^{2\pi} \sin^4 x \cos^3 x\,dx$  (vi) $\int_0^1 \vert{}5x-3\vert{}\,dx$
   (vii) $\int_0^{\sin^2 x} \sin^{-1}\sqrt{t}\,dt + \int_0^{\cos^2 x} \cos^{-1}\sqrt{t}\,dt$  (viii) $\int_0^1 \frac{\log(1+x)}{1+x^2}\,dx$
   (ix) $\int_0^\pi \frac{x\sin x}{1+\sin x}\,dx$  (x) $\int_{\pi/8}^{3\pi/8} \frac{1}{1+\sqrt{\tan x}}\,dx$
   (xi) $\int_0^\pi x[\sin^2(\sin x) + \cos^2(\cos x)]\,dx$
  
## 9.4 Bernoulli's Formula
  
$$\int uv\,dx = uv_{(1)} - u^{(1)}v_{(2)} + u^{(2)}v_{(3)} - u^{(3)}v_{(4)} + \dots$$
  
### EXERCISE 9.4
  
Evaluate:
1. $\int_0^1 x^3 e^{-2x}\,dx$
2. $\int_0^1 \frac{\sin(3\tan^{-1}x)\tan^{-1}x}{1+x^2}\,dx$
3. $\int_0^{1/\sqrt{2}} \frac{e^{\sin^{-1}x}\sin^{-1}x}{\sqrt{1-x^2}}\,dx$
4. $\int_0^{\pi/2} x^2 \cos 2x\,dx$
  
## 9.5 Improper Integrals
  
$$\int_a^\infty f(x)\,dx = \lim_{t \to \infty} \int_a^t f(x)\,dx, \quad \int_{-\infty}^a f(x)\,dx = \lim_{t \to -\infty} \int_t^a f(x)\,dx, \quad \int_{-\infty}^\infty f(x)\,dx = \lim_{t \to \infty} \int_{-t}^t f(x)\,dx$$
  
### EXERCISE 9.5
  
1. Evaluate: (i) $\int_0^{\pi/2} \frac{dx}{1+5\cos^2 x}$  (ii) $\int_0^{\pi/2} \frac{dx}{5+4\sin^2 x}$.
  
## 9.6 Reduction Formulae
  
$$\int_0^{\pi/2} \sin^n x\,dx = \int_0^{\pi/2} \cos^n x\,dx = \begin{cases} \frac{n-1}{n} \cdot \frac{n-3}{n-2} \cdots \frac{1}{2} \cdot \frac{\pi}{2}, & n = 2, 4, 6, \dots \\ \frac{n-1}{n} \cdot \frac{n-3}{n-2} \cdots \frac{2}{3}, & n = 3, 5, 7, \dots \end{cases}$$
  
$$\int_0^1 x^m(1-x)^n\,dx = \frac{m!\,n!}{(m+n+1)!}$$
  
### EXERCISE 9.6
  
1. Evaluate:
   (i) $\int_0^{\pi/2} \sin^{10}x\,dx$  (ii) $\int_0^{\pi/2} \cos^7 x\,dx$  (iii) $\int_0^{\pi/4} \sin^6 2x\,dx$  (iv) $\int_0^{\pi/6} \sin^5 3x\,dx$
   (v) $\int_0^{\pi/2} \sin^2 x \cos^4 x\,dx$  (vi) $\int_0^{2\pi} \sin^7 \frac{x}{4}\,dx$  (vii) $\int_0^{\pi/2} \sin^3\theta \cos^5\theta\,d\theta$  (viii) $\int_0^1 x^2(1-x)^3\,dx$
  
## 9.7 Gamma Integral
  
$$\Gamma(n) = \int_0^\infty e^{-x} x^{n-1}\,dx = (n-1)!, \quad \int_0^\infty e^{-ax} x^n\,dx = \frac{n!}{a^{n+1}} \quad (a > 0)$$
  
### EXERCISE 9.7
  
1. Evaluate: (i) $\int_0^\infty x^5 e^{-3x}\,dx$  (ii) $\int_0^{\pi/2} \frac{e^{-\tan x}}{\cos^6 x}\,dx$.
2. If $\int_0^\infty e^{-\alpha x^2} x^3\,dx = 32$, $\alpha > 0$, find $\alpha$.
  
## 9.8 Evaluation of a Bounded Plane Area by Integration
  
### 9.8.1 Area bounded by a curve, $x$-axis, and $x = a, x = b$
  
![Fig. 9.8](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQ6M_ZwIaKaLZSSeW6YqavyD24A_Y41mUR5Vdzjbqr4lg&s)
*Fig. 9.8: Curve above the $x$-axis ($A = \int_a^b y\,dx$)*
  
![Fig. 9.9](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQ6M_ZwIaKaLZSSeW6YqavyD24A_Y41mUR5Vdzjbqr4lg&s)
*Fig. 9.9: Curve below the $x$-axis ($A = -\int_a^b y\,dx = \left\vert{}\int_a^b y\,dx\right\vert{}$)*
  
![Fig. 9.10](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQ6M_ZwIaKaLZSSeW6YqavyD24A_Y41mUR5Vdzjbqr4lg&s)
*Fig. 9.10: Curve both above and below the $x$-axis*
  
### 9.8.2 Area bounded by a curve, $y$-axis, and $y = c, y = d$
  
![Fig. 9.11](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQ6M_ZwIaKaLZSSeW6YqavyD24A_Y41mUR5Vdzjbqr4lg&s)
*Fig. 9.11: Curve right of the $y$-axis ($A = \int_c^d x\,dy$)*
  
![Fig. 9.12](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQ6M_ZwIaKaLZSSeW6YqavyD24A_Y41mUR5Vdzjbqr4lg&s)
*Fig. 9.12: Curve left of the $y$-axis ($A = -\int_c^d x\,dy = \left\vert{}\int_c^d x\,dy\right\vert{}$)*
  
![Fig. 9.13](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQ6M_ZwIaKaLZSSeW6YqavyD24A_Y41mUR5Vdzjbqr4lg&s)
*Fig. 9.13: Curve on both sides of the $y$-axis*
  
#### Example 9.47
Find the area bounded by $6x + 5y = 30$, $x$-axis, $x = -1$, and $x = 3$.
  
![Fig. 9.14](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQ6M_ZwIaKaLZSSeW6YqavyD24A_Y41mUR5Vdzjbqr4lg&s)
*Fig. 9.14*
  
#### Example 9.48
Find the area bounded by $7x - 5y = 35$, $x$-axis, $x = -2$, and $x = 3$.
  
![Fig. 9.15](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQ6M_ZwIaKaLZSSeW6YqavyD24A_Y41mUR5Vdzjbqr4lg&s)
*Fig. 9.15*
  
#### Example 9.49
Find the area of the ellipse $\frac{x^2}{a^2} + \frac{y^2}{b^2} = 1$.
  
![Fig. 9.16](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQ6M_ZwIaKaLZSSeW6YqavyD24A_Y41mUR5Vdzjbqr4lg&s)
*Fig. 9.16*
  
![Fig. 9.17](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQ6M_ZwIaKaLZSSeW6YqavyD24A_Y41mUR5Vdzjbqr4lg&s)
*Fig. 9.17*
  
#### Example 9.50
Find the area bounded between the parabola $y^2 = 4ax$ and its latus rectum.
  
![Fig. 9.18](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQ6M_ZwIaKaLZSSeW6YqavyD24A_Y41mUR5Vdzjbqr4lg&s)
*Fig. 9.18*
  
![Fig. 9.19](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQ6M_ZwIaKaLZSSeW6YqavyD24A_Y41mUR5Vdzjbqr4lg&s)
*Fig. 9.19*
  
#### Example 9.51
Find the area bounded by the $y$-axis and the parabola $x = 5 - 4y - y^2$.
  
![Fig. 9.20](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQ6M_ZwIaKaLZSSeW6YqavyD24A_Y41mUR5Vdzjbqr4lg&s)
*Fig. 9.20*
  
#### Example 9.52
Find the area bounded by $x$-axis, $y = \sin x$, $x = 0$, and $x = 2\pi$.
  
![Fig. 9.21](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQ6M_ZwIaKaLZSSeW6YqavyD24A_Y41mUR5Vdzjbqr4lg&s)
*Fig. 9.21*
  
#### Example 9.53
Find the area bounded by $x$-axis, $y = \vert{}\cos x\vert{}$, $x = 0$, and $x = \pi$.
  
![Fig. 9.22](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQ6M_ZwIaKaLZSSeW6YqavyD24A_Y41mUR5Vdzjbqr4lg&s)
*Fig. 9.22*
  
### 9.8.3 Area bounded between two curves
  
![Fig. 9.23](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQ6M_ZwIaKaLZSSeW6YqavyD24A_Y41mUR5Vdzjbqr4lg&s)
*Fig. 9.23: $A = \int_a^b [y_U - y_L]\,dx$*
  
![Fig. 9.24](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQ6M_ZwIaKaLZSSeW6YqavyD24A_Y41mUR5Vdzjbqr4lg&s)
*Fig. 9.24: $A = \int_c^d [x_R - x_L]\,dy$*
  
![Fig. 9.25](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQ6M_ZwIaKaLZSSeW6YqavyD24A_Y41mUR5Vdzjbqr4lg&s)
*Fig. 9.25*
  
![Fig. 9.26](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQ6M_ZwIaKaLZSSeW6YqavyD24A_Y41mUR5Vdzjbqr4lg&s)
*Fig. 9.26*
  
![Fig. 9.27](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQ6M_ZwIaKaLZSSeW6YqavyD24A_Y41mUR5Vdzjbqr4lg&s)
*Fig. 9.27*
  
![Fig. 9.28](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQ6M_ZwIaKaLZSSeW6YqavyD24A_Y41mUR5Vdzjbqr4lg&s)
*Fig. 9.28*
  
![Fig. 9.29](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQ6M_ZwIaKaLZSSeW6YqavyD24A_Y41mUR5Vdzjbqr4lg&s)
*Fig. 9.29*
  
![Fig. 9.30](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQ6M_ZwIaKaLZSSeW6YqavyD24A_Y41mUR5Vdzjbqr4lg&s)
*Fig. 9.30*
  
![Fig. 9.31](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQ6M_ZwIaKaLZSSeW6YqavyD24A_Y41mUR5Vdzjbqr4lg&s)
*Fig. 9.31*
  
![Fig. 9.32](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQ6M_ZwIaKaLZSSeW6YqavyD24A_Y41mUR5Vdzjbqr4lg&s)
*Fig. 9.32*
  
![Fig. 9.33](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQ6M_ZwIaKaLZSSeW6YqavyD24A_Y41mUR5Vdzjbqr4lg&s)
*Fig. 9.33*
  
### EXERCISE 9.8
  
1. Find the area bounded by $3x - 2y + 6 = 0$, $x = -3$, $x = 1$, and the $x$-axis.
2. Find the area bounded by $2x - y + 1 = 0$, $y = -1$, $y = 3$, and the $y$-axis.
3. Find the area bounded by $2 + x - x^2 + y = 0$, the $x$-axis, $x = -3$, and $x = 3$.
4. Find the area bounded by the line $y = 2x + 5$ and the parabola $y = x^2 - 2x$.
5. Find the area between $y = \sin x$ and $y = \cos x$ from $x = 0$ to $x = \pi$.
6. Find the area bounded by $y = \tan x$, $y = \cot x$, $x = 0$, $x = \frac{\pi}{2}$, and $y = 0$.
7. Find the area bounded by $y^2 = x$ and $y = x - 2$.
8. Divide the square bounded by $x=0, x=4, y=0, y=4$ along $y^2 = 4x$ and $x^2 = 4y$ into three equal parts. Find the area of each part.
9. The curve $y = (x-2)^2 + 1$ has a minimum point $P$. Point $Q$ on the curve is such that slope of $PQ$ is $2$. Find the area bounded by the curve and chord $PQ$.
10. Find the area common to the circle $x^2 + y^2 = 16$ and the parabola $y^2 = 6x$.
  
## 9.9 Volume of a Solid Obtained by Revolving Area About an Axis
  
![Fig. 9.34](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQ6M_ZwIaKaLZSSeW6YqavyD24A_Y41mUR5Vdzjbqr4lg&s)
*Fig. 9.34*
  
![Fig. 9.35](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQ6M_ZwIaKaLZSSeW6YqavyD24A_Y41mUR5Vdzjbqr4lg&s)
*Fig. 9.35*
  
![Fig. 9.36](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQ6M_ZwIaKaLZSSeW6YqavyD24A_Y41mUR5Vdzjbqr4lg&s)
*Fig. 9.36: Solid of revolution about the $x$-axis ($V = \pi \int_a^b y^2\,dx$)*
  
![Fig. 9.37](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQ6M_ZwIaKaLZSSeW6YqavyD24A_Y41mUR5Vdzjbqr4lg&s)
*Fig. 9.37: Solid of revolution about the $y$-axis ($V = \pi \int_c^d x^2\,dy$)*
  
![Fig. 9.38](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQ6M_ZwIaKaLZSSeW6YqavyD24A_Y41mUR5Vdzjbqr4lg&s)
*Fig. 9.38*
  
![Fig. 9.39](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQ6M_ZwIaKaLZSSeW6YqavyD24A_Y41mUR5Vdzjbqr4lg&s)
*Fig. 9.39*
  
![Fig. 9.40](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQ6M_ZwIaKaLZSSeW6YqavyD24A_Y41mUR5Vdzjbqr4lg&s)
*Fig. 9.40*
  
![Fig. 9.41](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQ6M_ZwIaKaLZSSeW6YqavyD24A_Y41mUR5Vdzjbqr4lg&s)
*Fig. 9.41*
  
![Fig. 9.42](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQ6M_ZwIaKaLZSSeW6YqavyD24A_Y41mUR5Vdzjbqr4lg&s)
*Fig. 9.42*
  
![Fig. 9.43](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQ6M_ZwIaKaLZSSeW6YqavyD24A_Y41mUR5Vdzjbqr4lg&s)
*Fig. 9.43*
  
![Fig. 9.44](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQ6M_ZwIaKaLZSSeW6YqavyD24A_Y41mUR5Vdzjbqr4lg&s)
*Fig. 9.44*
  
![Fig. 9.45](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQ6M_ZwIaKaLZSSeW6YqavyD24A_Y41mUR5Vdzjbqr4lg&s)
*Fig. 9.45*
  
### EXERCISE 9.9
  
1. Volume generated by revolving $y = 2x^2, y = 0, x = 1$ about the $x$-axis.
2. Volume generated by revolving $y = e^{-2x}, y = 0, x = 0, x = 1$ about the $x$-axis.
3. Volume generated by revolving $x^2 = 1 + y, y = 3$ about the $y$-axis.
4. Volume generated when the region between $y = x$ and $y = x^2$ is rotated $360^\circ$ about the $x$-axis.
5. Volume of a right circular conical frustum (see Fig. 9.46).
  
![Fig. 9.46](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQ6M_ZwIaKaLZSSeW6YqavyD24A_Y41mUR5Vdzjbqr4lg&s)
*Fig. 9.46*
  
6. Volume of an ellipsoid obtained by revolving an ellipse with major axis $20\text{ cm}$ and minor axis $10\text{ cm}$ about its major axis.
  
## Summary
  
* **Definite integral as limit of sum:** $\int_a^b f(x)\,dx = \lim_{n \to \infty} \frac{b-a}{n} \sum_{r=1}^n f\left(a + (b-a)\frac{r}{n}\right)$.
* **Key Properties:** $\int_0^a f(x)\,dx = \int_0^a f(a-x)\,dx$; $\int_{-a}^a f(x)\,dx = 2\int_0^a f(x)\,dx$ (even) or $0$ (odd).
* **Bernoulli's Formula:** $\int uv\,dx = uv_{(1)} - u^{(1)}v_{(2)} + u^{(2)}v_{(3)} - \dots$.
* **Gamma Integral:** $\Gamma(n) = \int_0^\infty e^{-x} x^{n-1}\,dx = (n-1)!$, $\int_0^\infty e^{-ax}x^n\,dx = \frac{n!}{a^{n+1}}$.
* **Plane Area:** $A = \int_a^b (y_U - y_L)\,dx$ or $\int_c^d (x_R - x_L)\,dy$.
* **Volume of Revolution:** $V = \pi \int_a^b y^2\,dx$ (about $x$-axis) or $V = \pi \int_c^d x^2\,dy$ (about $y$-axis).