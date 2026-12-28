---
title: "Differentials and Partial Derivatives"
categories:
  - differentials-and-partial-derivatives
weight: 8
tags:
    - mid-term-2
summary: "Covers linear approximations, differentials, and error analysis (absolute, relative, and percentage errors) for functions of one variable. Extends calculus to functions of several variables, including limits and continuity of two-variable functions, partial derivatives, mixed partial derivatives, linear approximations and total differentials for multivariable functions, the multivariable chain rule, and Euler's theorem on homogeneous functions."
references:
  videos:
    - custom:
        title: "Linear Approximation"
        desc: "Linear Approximation and Differentials > Linear Approximation"
        url: "https://d1fiv8ydi7ukjo.cloudfront.net/manarkeni/video/228d05e0-ca3c-11ee-a924-89f9e5f6c7e4.mp4"
    - custom:
        title: "Errors: Absolute error, Relative error & Percentage error"
        desc: "Linear Approximation and Differentials > Errors: Absolute Error, Relative Error, and Percentage Error"
        url: "https://d1fiv8ydi7ukjo.cloudfront.net/manarkeni/video/74d18a70-bbbc-11ef-9ca9-ff9ef692fe6d.mp4"
    - custom:
        title: "Differentials"
        desc: "Linear Approximation and Differentials > Differentials"
        url: "https://d1fiv8ydi7ukjo.cloudfront.net/manarkeni/video/21f64310-d25e-11ee-88bf-2ba7b655c80f.mp4"
    - custom:
        title: "Functions of several variables"
        desc: "Functions of Several Variables > Recall of Limit and Continuity of Functions of One Variable"
        url: "https://d1fiv8ydi7ukjo.cloudfront.net/manarkeni/video/c476de80-5e29-11f0-90d6-a9de95fd3e95.mp4"
    - custom:
        title: "Continuity of functions of two variables"
        desc: "Limit and Continuity of Functions of Two Variables > Functions of two variables"
        url: "https://d1fiv8ydi7ukjo.cloudfront.net/manarkeni/video/114ee2e3-00e0-49ed-b8d0-299e1e3b6410.mp4"
    - custom:
        title: "Partial derivatives"
        desc: "Partial Derivatives"
        url: "https://d1fiv8ydi7ukjo.cloudfront.net/manarkeni/video/1d407140-b08b-11ef-a066-773dbd9c8333.mp4"
    - custom:
        title: "Introduction to partial derivatives"
        desc: "Partial Derivatives"
        url: "https://d1fiv8ydi7ukjo.cloudfront.net/manarkeni/video/2fe31680-19d7-11f0-8afa-190c7e3a592e.mp4"
    - custom:
        title: "Homogeneous Functions"
        desc: "Linear Approximation and Differential of a function of several variables > Homogeneous Functions and Euler’s Theorem"
        url: "https://d1fiv8ydi7ukjo.cloudfront.net/manarkeni/video/d7f48c2e-72a2-4869-9511-5ce836e70ef0.mp4"
    - youtube: C5RI5eLzVfo
    - youtube: vRw4ovZK1CQ
    - youtube: AXqhWeUEtQU
    - youtube: wqtr4Udz8AY
  links:
    - "[Errors and Differentials Interactive - GeoGebra](https://www.geogebra.org/m/fna5h6mj)"
    - "[Partial Differentiation Graphical Representation - GeoGebra](https://www.geogebra.org/m/mt4basdu)"
    - "[Tangent Approximation Interactive Applet - MIT Mathlets](https://mathlets.org/mathlets/tangent-approximation/)"
    - "[3D Surface & Partial Derivative Grapher - Desmos](https://www.desmos.com/3d)"
  books:
    - b1:
        title: "Calculus Volume 3 — Chapter 4: Differentiation of Functions of Several Variables"
        authors:
          - "Gilbert Strang"
          - "Edwin \"Jed\" Herman"
        publisher: "OpenStax"
        url: "https://openstax.org/books/calculus-volume-3/pages/4-introduction"
    - b2:
        title: "CLP-3 Multivariable Calculus"
        authors:
          - "Joel Feldman"
          - "Andrew Rechnitzer"
          - "Elyse Yeager"
        publisher: "University of British Columbia"
        url: "https://www.math.ubc.ca/~CLP/"
---
# Chapter 8: Differentials and Partial Derivatives
  
> "He who hasn't tasted bitter things hasn't earned sweet things" — **Gottfried Wilhelm Leibniz**
  
![Gottfried W Leibniz (1646-1716)](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQ6M_ZwIaKaLZSSeW6YqavyD24A_Y41mUR5Vdzjbqr4lg&s)
*Gottfried W. Leibniz (1646–1716)*
  
## 8.1 Introduction
  
### Motivation
  
In real life we have to deal with many functions. Many times we have to estimate the change in the function due to change in the independent variable. Here are some real-life situations:
  
* Suppose that a thin circular metal plate is heated uniformly. Then its radius increases and hence its area also increases. Suppose we can measure the approximate increase in the radius. How can we estimate the increase in the area of a circular plate?
* Suppose water is getting filled in a water tank that is in the shape of an inverted right circular cone. In this process the height of the water level changes, the radius of the water level changes and the volume of the water in the tank changes as time changes. In a small interval of time, if we can measure the change in the height and change in the radius, how can we estimate the change in the volume of the water in the interval?
* A satellite is launched into space from a launch pad. A camera is being set up to observe the launch at a safe distance from the launch pad. As the satellite lifts up, the camera's angle of elevation changes. If we know the two consecutive angles of elevation within a small interval of time, how can we estimate the distance traveled by the satellite during that short interval of time?
  
To address these types of questions, we shall use the ideas of derivatives and partial derivatives to find linear approximations and differentials of the functions involved.
  
![Fig. 8.1](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQ6M_ZwIaKaLZSSeW6YqavyD24A_Y41mUR5Vdzjbqr4lg&s)
*Fig. 8.1*
  
![Fig. 8.2 Tangent Line](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQ6M_ZwIaKaLZSSeW6YqavyD24A_Y41mUR5Vdzjbqr4lg&s)
*Fig. 8.2: Tangent Line*
  
From the figures above it is clear that among these straight lines, only the tangent line to the graph of $f(x)$ at $x = 3$ gives a good approximation near the point $x = 3$. Basically, we are "linearizing" the given function at a selected point $(3, 2)$.
  
### Learning Objectives
  
Upon completion of this chapter, students will be able to:
* Calculate the linear approximation of a function of one variable at a point.
* Approximate the value of a function using its linear approximation without calculators.
* Calculate the differential of a function.
* Apply linear approximation and differentials in problems from real-life situations.
* Find partial derivatives of a function of more than one variable.
* Calculate the linear approximation of a function of two or more variables.
* Determine if a given function of several variables is homogeneous or not.
* Apply Euler's theorem for homogeneous functions.
  
---
  
## 8.2 Linear Approximation and Differentials
  
### 8.2.1 Linear Approximation
  
Let $f : (a, b) \to \mathbb{R}$ be a differentiable function and $x \in (a, b)$. Since $f$ is differentiable at $x$, we have:
  
$$
\lim_{\Delta x \to 0} \frac{f(x + \Delta x) - f(x)}{\Delta x} = f'(x) \tag{1}
$$
  
If $\Delta x$ is small, then by (1) we have:
  
$$
f(x + \Delta x) - f(x) \approx f'(x)\Delta x \tag{2}
$$
  
which is equivalent to:
  
$$
f(x + \Delta x) \approx f(x) + f'(x)\Delta x \tag{3}
$$
  
where $\approx$ means "approximately equal".
  
$$\text{change in the output} = \Delta y = \Delta f = f(x + \Delta x) - f(x) \approx f'(x)\Delta x.$$
  
#### Definition 8.1 (Linear Approximation)
  
Let $f : (a, b) \to \mathbb{R}$ be a differentiable function and $x_0 \in (a, b)$. We define the linear approximation $L$ of $f$ at $x_0$ by:
  
$$
L(x) = f(x_0) + f'(x_0)(x - x_0), \quad \forall x \in (a, b) \tag{4}
$$
  
![Fig. 8.3 Linear Approximation by Tangent Line](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQ6M_ZwIaKaLZSSeW6YqavyD24A_Y41mUR5Vdzjbqr4lg&s)
*Fig. 8.3: Linear Approximation by Tangent Line*
  
$$
\text{Error} = f(x) - L(x) = f(x) - f(x_0) - f'(x_0)(x - x_0) \tag{5}
$$
  
#### Example 8.1
Find the linear approximation for $f(x) = \sqrt{1+x}$, $x \ge -1$, at $x_0 = 3$. Use the linear approximation to estimate $f(3.2)$.
  
**Solution:**
$L(x) = f(x_0) + f'(x_0)(x - x_0)$. Here $x_0 = 3, \Delta x = 0.2$, $f(3) = \sqrt{1+3} = 2$, and $f'(x) = \frac{1}{2\sqrt{1+x}} \implies f'(3) = \frac{1}{4}$.
Thus $L(x) = 2 + \frac{1}{4}(x - 3) = \frac{x}{4} + \frac{5}{4}$.
Now, $f(3.2) = \sqrt{4.2} \approx L(3.2) = \frac{3.2}{4} + \frac{5}{4} = 2.050$.
  
### 8.2.2 Errors: Absolute Error, Relative Error, and Percentage Error
  
Taking $h = x - x_0$, we get $x = x_0 + h$, then (5) becomes:
  
$$
E(h) = f(x_0 + h) - f(x_0) - f'(x_0)h \tag{6}
$$
  
#### Definition 8.2
$$\text{Absolute error} = |\text{Actual value} - \text{Approximate value}|$$
  
#### Definition 8.3
If the actual value is not zero, then:
$$\text{Relative error} = \frac{|\text{Actual value} - \text{Approximate value}|}{\text{Actual value}}$$
$$\text{Percentage error} = \text{Relative error} \times 100$$
  
> **Note:** Absolute error has a unit of measurement, whereas relative error and percentage error are unit-free.
  
#### Example 8.2
Use linear approximation to find an approximate value of $\sqrt{9.2}$ without using a calculator.
  
**Solution:**
Choose $f(x) = \sqrt{x}, x_0 = 9, \Delta x = 0.2$. Then $f'(9) = \frac{1}{2\sqrt{9}} = \frac{1}{6}$.
$$\sqrt{9.2} \approx f(9) + f'(9)(0.2) = 3 + \frac{0.2}{6} = 3.03333.$$
  
#### Example 8.3
Assume the shape of a soap bubble is a sphere. Use linear approximation to approximate the increase in surface area as its radius increases from $5\text{ cm}$ to $5.2\text{ cm}$. Also calculate the percentage error.
  
**Solution:**
$S(r) = 4\pi r^2$.
$$S(5.2) - S(5) \approx S'(5)(0.2) = 8\pi(5)(0.2) = 8\pi\text{ cm}^2.$$
Exact change: $S(5.2) - S(5) = 108.16\pi - 100\pi = 8.16\pi\text{ cm}^2$.
$$\text{Percentage error} = \frac{|8.16\pi - 8\pi|}{8.16\pi} \times 100 = 1.9607\%.$$
  
#### Example 8.4
A right circular cylinder has radius $r = 10\text{ cm}$ and height $h = 20\text{ cm}$. Suppose the radius increases from $10\text{ cm}$ to $10.1\text{ cm}$ and the height does not change. Estimate the change in volume and calculate the relative error and percentage error.
  
**Solution:**
$V(r) = \pi r^2 h = 20\pi r^2$.
$$V(10.1) - V(10) \approx V'(10)(0.1) = 40\pi(10)(0.1) = 40\pi\text{ cm}^3.$$
Exact change: $2040.2\pi - 2000\pi = 40.2\pi\text{ cm}^3$.
$$\text{Relative error} = \frac{|40.2\pi - 40\pi|}{40.2\pi} = \frac{1}{201} = 0.00497, \quad \text{Percentage error} = 0.497\%.$$
  
### EXERCISE 8.1
  
1. Let $f(x) = \sqrt[3]{x}$. Find the linear approximation at $x = 27$. Use the linear approximation to approximate $\sqrt[3]{27.2}$.
2. Use the linear approximation to find approximate values of: (i) $(123)^{\frac{2}{3}}$  (ii) $\sqrt[4]{15}$  (iii) $\sqrt[3]{26}$.
3. Find a linear approximation for the following functions at the indicated points:
   (i) $f(x) = x^3 - 5x + 12, x_0 = 2$  (ii) $g(x) = \sqrt{x^2 + 9}, x_0 = -4$  (iii) $h(x) = \frac{x}{x+1}, x_0 = 1$.
4. The radius of a circular plate is measured as $12.65\text{ cm}$ instead of the actual length $12.5\text{ cm}$. Find: (i) Absolute error, (ii) Relative error, (iii) Percentage error in calculating change in area.
5. A sphere is made of ice having radius $10\text{ cm}$. Its radius decreases from $10\text{ cm}$ to $9.8\text{ cm}$. Find approximations for: (i) change in the volume, (ii) change in the surface area.
6. The time $T$, taken for a complete oscillation of a simple pendulum with length $l$, is given by $T = 2\pi \sqrt{\frac{l}{g}}$, where $g$ is a constant. Find the approximate percentage error in the calculated value of $T$ corresponding to an error of $2\%$ in $l$.
7. Show that the percentage error in the $n^{\text{th}}$ root of a number is approximately $\frac{1}{n}$ times the percentage error in the number.
  
### 8.2.3 Differentials
  
#### Definition 8.4
Let $f : (a, b) \to \mathbb{R}$ be a differentiable function. For $x \in (a, b)$ and $\Delta x$ the increment given to $x$, we define the differential of $f$ by:
  
$$
df = f'(x)\Delta x \quad \text{and} \quad dx = \Delta x \implies df = f'(x)\,dx \tag{8}
$$
  
![Fig. 8.4 Linear Approximation and Differential](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQ6M_ZwIaKaLZSSeW6YqavyD24A_Y41mUR5Vdzjbqr4lg&s)
*Fig. 8.4: Linear Approximation and Differential*
  
| S. No. | Function | Derivative | Differential |
| :--- | :--- | :--- | :--- |
| 1 | $f(x) = x^n$ | $f'(x) = nx^{n-1}$ | $df = nx^{n-1}\,dx$ |
| 2 | $f(x) = \cos(x^2+7x)$ | $f'(x) = -\sin(x^2+7x)(2x+7)$ | $df = -\sin(x^2+7x)(2x+7)\,dx$ |
| 3 | $f(x) = \cot(x^2)$ | $f'(x) = -\operatorname{cosec}^2(x^2)2x$ | $df = -\operatorname{cosec}^2(x^2)2x\,dx$ |
| 4 | $f(x) = \sin^{-1}(x)$ | $f'(x) = \frac{1}{\sqrt{1-x^2}}$ | $df = \frac{1}{\sqrt{1-x^2}}\,dx$ |
| 5 | $f(x) = \tan^{-1}x$ | $f'(x) = \frac{1}{1+x^2}$ | $df = \frac{1}{1+x^2}\,dx$ |
| 6 | $f(x) = e^{x^3-5x+7}$ | $f'(x) = e^{x^3-5x+7}(3x^2-5)$ | $df = e^{x^3-5x+7}(3x^2-5)\,dx$ |
| 7 | $f(x) = \log(x^2+1)$ | $f'(x) = \frac{2x}{x^2+1}$ | $df = \frac{2x}{x^2+1}\,dx$ |
  
#### Properties of Differentials
1. If $f$ is constant, $df = 0$.
2. If $f(x) = x$, $df = 1\,dx$.
3. $d(cf) = cf'(x)\,dx$.
4. $d(f+g) = df + dg = f'(x)\,dx + g'(x)\,dx$.
5. $d(fg) = f\,dg + g\,df$.
6. $d(f/g) = \frac{g\,df - f\,dg}{g^2}$ ($g(x) \ne 0$).
7. Chain rule: if $h = f \circ g$, $dh = f'(g(x))g'(x)\,dx$.
8. If $h(x) = e^{f(x)}$, $dh = e^{f(x)}f'(x)\,dx$.
9. If $g(x) = \log(f(x))$ ($f(x) > 0$), $dg = \frac{f'(x)}{f(x)}\,dx$.
  
### EXERCISE 8.2
  
1. Find differential $dy$ for:
   (i) $y = \frac{(1-2x)^3}{3-4x}$  (ii) $y = (3+\sin(2x))^{2/3}$  (iii) $y = e^{x^2-5x+7}\cos(x^2-1)$.
2. Find $df$ for $f(x) = x^2 + 3x$ and evaluate it for: (i) $x = 2, dx = 0.1$  (ii) $x = 3, dx = 0.02$.
3. Find $\Delta f$ and $df$ for: (i) $f(x) = x^3 - 2x^2; x = 2, \Delta x = dx = 0.5$  (ii) $f(x) = x^2 + 2x + 3; x = -0.5, \Delta x = dx = 0.1$.
4. Assuming $\log_{10} e = 0.4343$, find an approximate value of $\log_{10} 1003$.
5. The trunk of a tree has diameter $30\text{ cm}$. During the following year, the circumference grew $6\text{ cm}$.
   (i) Approximately, how much did the tree's diameter grow?
   (ii) What is the percentage increase in area of the tree's cross-section?
6. An egg of a particular bird is very nearly spherical. If the inside radius is $5\text{ mm}$ and outside radius is $5.3\text{ mm}$, find the volume of the shell approximately.
7. If the radius of an artery is increased from $2\text{ mm}$ to $2.1\text{ mm}$, how much is the cross-sectional area increased approximately?
8. Voting population: $V(t) = 30 + 12t^2 - t^3, 0 \le t \le 8$. Find approximate change from $t = 4$ to $t = 4\frac{1}{6}$ year.
9. Words learned: $y = 52\sqrt{x}, 0 \le x \le 9$. Approximate words learned when $x$ changes from (i) $1$ to $1.1$ hour, (ii) $4$ to $4.1$ hour.
10. Circular plate expands from $10.5\text{ cm}$ to $10.75\text{ cm}$. Find approximate change and percentage change in area.
11. Coat of paint of thickness $0.2\text{ cm}$ applied to a cube of edge $10\text{ cm}$. Find approximate and exact paint used.
  
---
  
## 8.3 Functions of Several Variables
  
Consider $g(x, y) = 30 - x^2 - y^2$. For fixed $y = 3$, $g(x, 3) = 21 - x^2$ is a parabola obtained by intersecting the paraboloid with $y = 3$. Similarly, $g(2, y) = 26 - y^2$ is obtained by intersecting with $x = 2$.
  
![Fig. 8.5](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQ6M_ZwIaKaLZSSeW6YqavyD24A_Y41mUR5Vdzjbqr4lg&s)
*Fig. 8.5*
  
![Fig. 8.6](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQ6M_ZwIaKaLZSSeW6YqavyD24A_Y41mUR5Vdzjbqr4lg&s)
*Fig. 8.6*
  
### 8.3.1 Recall of Limit and Continuity of Functions of One Variable
  
#### Definition 8.5 (Limit of a Function)
$\forall \epsilon > 0, \exists \delta > 0$ such that $|f(x) - L| < \epsilon$ whenever $0 < |x - x_0| < \delta$.
  
![Fig. 8.7](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQ6M_ZwIaKaLZSSeW6YqavyD24A_Y41mUR5Vdzjbqr4lg&s)
*Fig. 8.7*
  
![Fig. 8.8](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQ6M_ZwIaKaLZSSeW6YqavyD24A_Y41mUR5Vdzjbqr4lg&s)
*Fig. 8.8*
  
---
  
## 8.4 Limit and Continuity of Functions of Two Variables
  
For $(u, v) \in \mathbb{R}^2$ and $r > 0$, an $r$-neighbourhood is the open disc:
$$B_r((u, v)) = \{(x, y) \in \mathbb{R}^2 \mid (x - u)^2 + (y - v)^2 < r^2\}.$$
  
#### Definition 8.6 (Limit of a Function)
$$\lim_{(x, y) \to (u, v)} F(x, y) = L$$
  
![Fig. 8.9 Limit of a function](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQ6M_ZwIaKaLZSSeW6YqavyD24A_Y41mUR5Vdzjbqr4lg&s)
*Fig. 8.9: Limit of a function*
  
#### Definition 8.7 (Continuity)
$F$ is continuous at $(u, v)$ if:
1. $F$ is defined at $(u, v)$,
2. $\lim_{(x, y) \to (u, v)} F(x, y) = L$ exists,
3. $L = F(u, v)$.
  
![Fig. 8.10 Continuity of a function](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQ6M_ZwIaKaLZSSeW6YqavyD24A_Y41mUR5Vdzjbqr4lg&s)
*Fig. 8.10: Continuity of a function*
  
### EXERCISE 8.3
  
1. Evaluate $\lim_{(x,y)\to(1,2)} \frac{3x^2 - xy}{x^2 + y^2 + 3}$, if it exists.
2. Evaluate $\lim_{(x,y)\to(0,0)} \cos\left(\frac{x^3 + y^2}{x + y + 2}\right)$, if it exists.
3. Let $f(x, y) = \frac{y^2 - xy}{\sqrt{x} - \sqrt{y}}$ for $(x, y) \ne (0, 0)$. Show that $\lim_{(x,y)\to(0,0)} f(x, y) = 0$.
4. Evaluate $\lim_{(x,y)\to(0,0)} \cos\left(\frac{e^x \sin y}{y}\right)$, if it exists.
5. Let $g(x, y) = \frac{x^2 y}{x^4 + y^2}$ for $(x, y) \ne (0, 0)$ and $g(0, 0) = 0$.
   (i) Show $\lim_{(x,y)\to(0,0)} g(x, y) = 0$ along every line $y = mx$.
   (ii) Show $\lim_{(x,y)\to(0,0)} g(x, y) = \frac{k}{1 + k^2}$ along every parabola $y = kx^2, k \ne 0$.
6. Show that $f(x, y) = \frac{x^2 - y^2}{y^2 + 1}$ is continuous at every $(x, y) \in \mathbb{R}^2$.
7. Let $g(x, y) = \frac{e^y \sin x}{x}$ for $x \ne 0$ and $g(0, 0) = 1$. Show that $g$ is continuous at $(0, 0)$.
  
---
  
## 8.5 Partial Derivatives
  
![Fig. 8.11](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQ6M_ZwIaKaLZSSeW6YqavyD24A_Y41mUR5Vdzjbqr4lg&s)
*Fig. 8.11*
  
![Fig. 8.12](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQ6M_ZwIaKaLZSSeW6YqavyD24A_Y41mUR5Vdzjbqr4lg&s)
*Fig. 8.12*
  
#### Definition 8.8
Let $A = \{(x, y) \mid a < x < b, c < y < d\} \subset \mathbb{R}^2$, $F : A \to \mathbb{R}$, and $(x_0, y_0) \in A$:
(i) $\frac{\partial F}{\partial x}(x_0, y_0) = \lim_{h \to 0} \frac{F(x_0 + h, y_0) - F(x_0, y_0)}{h}$ (if the limit exists).
(ii) $\frac{\partial F}{\partial y}(x_0, y_0) = \lim_{k \to 0} \frac{F(x_0, y_0 + k) - F(x_0, y_0)}{k}$ (if the limit exists).
  
#### Theorem 8.1 (Clairaut's Theorem)
If $f_{xy}$ and $f_{yx}$ exist and are continuous in $A$, then $f_{xy} = f_{yx}$ in $A$.
  
#### Definition 8.9 (Harmonic Function & Laplace's Equation)
A function $u : A \to \mathbb{R}$ is said to be **harmonic** in $A$ if it satisfies Laplace's equation:
$$\frac{\partial^2 u}{\partial x^2} + \frac{\partial^2 u}{\partial y^2} = 0, \quad \forall (x, y) \in A.$$
  
### EXERCISE 8.4
  
1. Find partial derivatives at the indicated points:
   (i) $f(x, y) = 3x^2 - 2xy + y^2 + 5x + 2, (2, -5)$
   (ii) $g(x, y) = 3x^2 + y^2 + 5x + 2, (1, -2)$
   (iii) $h(x, y, z) = x\sin(xy) + z^2 x, (2, \frac{\pi}{4}, 1)$
   (iv) $G(x, y) = e^{x+3y}\log(x^2 + y^2), (-1, 1)$.
2. Find $f_x, f_y$ and show $f_{xy} = f_{yx}$ for:
   (i) $f(x, y) = \frac{3x}{y + \sin x}$  (ii) $f(x, y) = \tan^{-1}\left(\frac{x}{y}\right)$  (iii) $f(x, y) = \cos(x^2 - 3xy)$.
3. If $U(x, y, z) = \frac{x^2 + y^2}{xy} + 3z^2 y$, find $\frac{\partial U}{\partial x}, \frac{\partial U}{\partial y}, \frac{\partial U}{\partial z}$.
4. If $U(x, y, z) = \log(x^3 + y^3 + z^3)$, find $\frac{\partial U}{\partial x} + \frac{\partial U}{\partial y} + \frac{\partial U}{\partial z}$.
5. Find $g_{xx}, g_{yy}, g_{xy}, g_{yx}$ for: (i) $g(x, y) = xe^y + 3x^2 y$  (ii) $g(x, y) = \log(5x + 3y)$  (iii) $g(x, y) = x^2 + 3xy - 7y + \cos(5x)$.
6. Let $w(x, y, z) = \frac{1}{\sqrt{x^2+y^2+z^2}}$. Show $\frac{\partial^2 w}{\partial x^2} + \frac{\partial^2 w}{\partial y^2} + \frac{\partial^2 w}{\partial z^2} = 0$.
7. If $V(x, y) = e^x(x\cos y - y\sin y)$, prove $\frac{\partial^2 V}{\partial x^2} + \frac{\partial^2 V}{\partial y^2} = 0$.
8. If $w(x, y) = xy + \sin(xy)$, prove $\frac{\partial^2 w}{\partial y\partial x} = \frac{\partial^2 w}{\partial x\partial y}$.
9. If $v(x, y, z) = x^3 + y^3 + z^3 + 3xyz$, show $\frac{\partial^2 v}{\partial y\partial z} = \frac{\partial^2 v}{\partial z\partial y}$.
10. Calculator firm: $R(x, y) = 80x + 90y + 0.04xy - 0.05x^2 - 0.05y^2$, $C(x, y) = 8x + 6y + 2000$.
    (i) Find profit function $P(x, y)$.
    (ii) Find $\frac{\partial P}{\partial x}(1200, 1800)$ and $\frac{\partial P}{\partial y}(1200, 1800)$ and interpret.
  
---
  
## 8.6 Linear Approximation and Differential of a Function of Several Variables
  
#### Definition 8.10 (Two Variables)
(i) Linear approximation at $(x_0, y_0)$:
$$L(x, y) = F(x_0, y_0) + \left.\frac{\partial F}{\partial x}\right|_{(x_0, y_0)}(x - x_0) + \left.\frac{\partial F}{\partial y}\right|_{(x_0, y_0)}(y - y_0)$$
(ii) Differential:
$$dF = \frac{\partial F}{\partial x}\,dx + \frac{\partial F}{\partial y}\,dy$$
  
#### Definition 8.11 (Three Variables)
(i) Linear approximation at $(x_0, y_0, z_0)$:
$$L(x, y, z) = F(x_0, y_0, z_0) + \left.\frac{\partial F}{\partial x}\right|_{(x_0, y_0, z_0)}(x - x_0) + \left.\frac{\partial F}{\partial y}\right|_{(x_0, y_0, z_0)}(y - y_0) + \left.\frac{\partial F}{\partial z}\right|_{(x_0, y_0, z_0)}(z - z_0)$$
(ii) Differential:
$$dF = \frac{\partial F}{\partial x}\,dx + \frac{\partial F}{\partial y}\,dy + \frac{\partial F}{\partial z}\,dz$$
  
![Fig. 8.13 Linear Approximation by Tangent Plane](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQ6M_ZwIaKaLZSSeW6YqavyD24A_Y41mUR5Vdzjbqr4lg&s)
*Fig. 8.13: Linear Approximation by Tangent Plane*
  
### EXERCISE 8.5
  
1. Find linear approximation for $w(x, y) = x^3 - 3xy + 2y^2$ at $(1, -1)$.
2. Find linear approximation for $z(x, y) = x^2 y + 3xy^4$ at $(2, -1)$.
3. Find differential $dv$ for $v(x, y) = x^2 - xy + \frac{1}{4}y^2 + 7$.
4. Find differential $dV$ for $V(x, y, z) = xy + yz + zx$.
  
### 8.6.1 Function of Function Rule (Chain Rule)
  
#### Theorem 8.2
If $W = W(x, y)$ where $x = x(t), y = y(t)$:
$$\frac{dW}{dt} = \frac{\partial W}{\partial x}\frac{dx}{dt} + \frac{\partial W}{\partial y}\frac{dy}{dt} \tag{16}$$
  
![Fig. 8.14](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQ6M_ZwIaKaLZSSeW6YqavyD24A_Y41mUR5Vdzjbqr4lg&s)
*Fig. 8.14*
  
#### Theorem 8.3
If $W = W(x, y)$ where $x = x(s, t), y = y(s, t)$:
$$\frac{\partial W}{\partial s} = \frac{\partial W}{\partial x}\frac{\partial x}{\partial s} + \frac{\partial W}{\partial y}\frac{\partial y}{\partial s}, \qquad \frac{\partial W}{\partial t} = \frac{\partial W}{\partial x}\frac{\partial x}{\partial t} + \frac{\partial W}{\partial y}\frac{\partial y}{\partial t} \tag{17, 18}$$
  
![Fig. 8.15](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQ6M_ZwIaKaLZSSeW6YqavyD24A_Y41mUR5Vdzjbqr4lg&s)
*Fig. 8.15*
  
### EXERCISE 8.6
  
1. $u = x^2 y + 3xy^4, x = e^t, y = \sin t$. Find $\frac{du}{dt}$ at $t = 0$.
2. $u = xy^2 z^3, x = \sin t, y = \cos t, z = 1 + e^{2t}$. Find $\frac{du}{dt}$.
3. $w = x^2 + y^2 + z^2, x = e^t, y = e^t\sin t, z = e^t\cos t$. Find $\frac{dw}{dt}$.
4. $U = xyz, x = e^{-t}, y = e^{-t}\cos t, z = \sin t$. Find $\frac{dU}{dt}$.
5. $w = 6x^3 - 3xy + 2y^2, x = e^s, y = \cos s$. Find $\frac{dw}{ds}$ at $s = 0$.
6. $z = x\tan^{-1}(xy), x = t^2, y = se^t$. Find $\frac{\partial z}{\partial s}, \frac{\partial z}{\partial t}$ at $s = t = 1$.
7. $U = e^x\sin y, x = st^2, y = s^2 t$. Find $\frac{\partial U}{\partial s}, \frac{\partial U}{\partial t}$ at $s = t = 1$.
8. $z = x^3 - 3x^2 y^3, x = se^t, y = se^{-t}$. Find $\frac{\partial z}{\partial s}, \frac{\partial z}{\partial t}$.
9. $W = xy + yz + zx, x = u - v, y = uv, z = u + v$. Find $\frac{\partial W}{\partial u}, \frac{\partial W}{\partial v}$ at $\left(\frac{1}{2}, 1\right)$.
  
### 8.6.2 Homogeneous Functions and Euler's Theorem
  
#### Definition 8.12
$F(x, y)$ is **homogeneous of degree $p$** if $F(\lambda x, \lambda y) = \lambda^p F(x, y)$.
  
#### Theorem 8.4 (Euler's Theorem)
If $F(x, y)$ is homogeneous of degree $p$ with continuous partial derivatives:
$$x\frac{\partial F}{\partial x} + y\frac{\partial F}{\partial y} = pF$$
For three variables:
$$x\frac{\partial F}{\partial x} + y\frac{\partial F}{\partial y} + z\frac{\partial F}{\partial z} = pF$$
  
### EXERCISE 8.7
  
1. Determine whether homogeneous and find degree:
   (i) $f(x, y) = x^2 y + 6x^3 + 7$  (ii) $h(x, y) = \frac{6x^2 y^3 - \pi y^5 + 9x^4 y}{2020x^2 + 2019y^2}$
   (iii) $g(x, y, z) = \frac{\sqrt{3x^2 + 5y^2 + z^2}}{4x + 7y}$  (iv) $U(x, y, z) = xy + \sin\left(\frac{y^2 - 2z^2}{xy}\right)$.
2. Prove $f(x, y) = x^3 - 2x^2 y + 3xy^2 + y^3$ is homogeneous and verify Euler's Theorem.
3. Prove $g(x, y) = x\log\left(\frac{y}{x}\right)$ is homogeneous and verify Euler's Theorem.
4. If $u = \frac{x^2 + y^2}{\sqrt{x+y}}$, prove $x\frac{\partial u}{\partial x} + y\frac{\partial u}{\partial y} = \frac{3}{2}u$.
5. If $v = \log\left(\frac{x^2 + y^2}{x+y}\right)$, prove $x\frac{\partial v}{\partial x} + y\frac{\partial v}{\partial y} = 1$.
6. If $w = \log\left(\frac{5x^3 y^4 + 7y^2 xz^4 - 75y^3 z^4}{x^2 + y^2}\right)$, find $x\frac{\partial w}{\partial x} + y\frac{\partial w}{\partial y} + z\frac{\partial w}{\partial z}$.
  
---
  
## EXERCISE 8.8 (Multiple Choice Questions)
  
1. Circular template radius $10\text{ cm}$, error $0.02\text{ cm}$. Percentage error in area:
   (1) $0.2\%$  (2) $0.4\%$  (3) $0.04\%$  (4) $0.08\%$
2. Percentage error of fifth root of $31$ is approximately how many times the percentage error in $31$?
   (1) $\frac{1}{31}$  (2) $\frac{1}{5}$  (3) $5$  (4) $31$
3. If $u(x, y) = e^{x^2 + y^2}$, then $\frac{\partial u}{\partial x}$ equals:
   (1) $e^{x^2 + y^2}$  (2) $2xu$  (3) $x^2 u$  (4) $y^2 u$
4. If $v(x, y) = \log(e^x + e^y)$, then $\frac{\partial v}{\partial x} + \frac{\partial v}{\partial y}$ equals:
   (1) $e^x + e^y$  (2) $\frac{1}{e^x + e^y}$  (3) $2$  (4) $1$
5. If $w(x, y) = x^y, x > 0$, then $\frac{\partial w}{\partial x}$ equals:
   (1) $x^y\log x$  (2) $y\log x$  (3) $yx^{y-1}$  (4) $x\log y$
6. If $f(x, y) = e^{xy}$, then $\frac{\partial^2 f}{\partial x\partial y}$ equals:
   (1) $xye^{xy}$  (2) $(1+xy)e^{xy}$  (3) $(1+y)e^{xy}$  (4) $(1+x)e^{xy}$
7. Side of a cube is $4\text{ cm}$ with error $0.1\text{ cm}$. Error in volume:
   (1) $0.4\text{ cu.cm}$  (2) $0.45\text{ cu.cm}$  (3) $2\text{ cu.cm}$  (4) $4.8\text{ cu.cm}$
8. Change in surface area $S = 6x^2$ from $x_0$ to $x_0 + dx$:
   (1) $12x_0 + dx$  (2) $12x_0\,dx$  (3) $6x_0\,dx$  (4) $6x_0 + dx$
9. Approximate change in volume $V$ of a cube of side $x\text{ m}$ when side increases by $1\%$:
   (1) $0.3x\,dx\text{ m}^3$  (2) $0.03x\text{ m}^3$  (3) $0.03x^2\text{ m}^3$  (4) $0.03x^3\text{ m}^3$
10. If $g = 3x^2 - 5y + 2y^2, x = e^t, y = \cos t$, then $\frac{dg}{dt}$ equals:
    (1) $6e^{2t} + 5\sin t - 4\cos t\sin t$  (2) $6e^{2t} - 5\sin t + 4\cos t\sin t$  (3) $3e^{2t} + 5\sin t + 4\cos t\sin t$  (4) $3e^{2t} - 5\sin t + 4\cos t\sin t$
11. If $f(x) = \frac{x}{x+1}$, its differential is:
    (1) $\frac{1}{(x+1)^2}\,dx$  (2) $\frac{-1}{(x+1)^2}\,dx$  (3) $\frac{1}{x+1}\,dx$  (4) $\frac{-1}{x+1}\,dx$
12. If $u = x^2 + 3xy + y - 2019$, then $\left.\frac{\partial u}{\partial x}\right|_{(4, -5)}$ equals:
    (1) $-4$  (2) $-3$  (3) $-7$  (4) $13$
13. Linear approximation for $g(x) = \cos x$ at $x = \frac{\pi}{2}$:
    (1) $x + \frac{\pi}{2}$  (2) $-x + \frac{\pi}{2}$  (3) $x - \frac{\pi}{2}$  (4) $-x - \frac{\pi}{2}$
14. If $w = x^2(y-z) + y^2(z-x) + z^2(x-y)$, then $\frac{\partial w}{\partial x} + \frac{\partial w}{\partial y} + \frac{\partial w}{\partial z}$ is:
    (1) $xy + yz + zx$  (2) $x(y+z)$  (3) $y(z+x)$  (4) $0$
15. If $f = xy + yz + zx$, then $f_x - f_z$ equals:
    (1) $z - x$  (2) $y - z$  (3) $x - z$  (4) $y - x$
  
---
  
## Summary
  
* **Linear approximation (1 variable):** $L(x) = f(x_0) + f'(x_0)(x - x_0)$.
* **Absolute error:** $|\text{Actual value} - \text{Approximate value}|$.
* **Relative error:** $\frac{|\text{Actual} - \text{Approximate}|}{\text{Actual}}$; **Percentage error** $= \text{Relative error} \times 100$.
* **Differential (1 variable):** $df = f'(x)\,dx$.
* **Clairaut's Theorem:** If $f_{xy}, f_{yx}$ exist and are continuous, $f_{xy} = f_{yx}$.
* **Laplace's Equation (harmonic function):** $\frac{\partial^2 u}{\partial x^2} + \frac{\partial^2 u}{\partial y^2} = 0$.
* **Linear approximation (2 variables):** $L(x, y) = F(x_0, y_0) + F_x(x_0, y_0)(x - x_0) + F_y(x_0, y_0)(y - y_0)$.
* **Differential (2 variables):** $dF = F_x\,dx + F_y\,dy$.
* **Chain Rule:** $\frac{dw}{dt} = \frac{\partial w}{\partial x}\frac{dx}{dt} + \frac{\partial w}{\partial y}\frac{dy}{dt}$.
* **Euler's Theorem:** For homogeneous $F(x, y)$ of degree $p$, $x\frac{\partial F}{\partial x} + y\frac{\partial F}{\partial y} = pF$.