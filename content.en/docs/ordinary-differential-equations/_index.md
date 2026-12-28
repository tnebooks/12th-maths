---
title: "Ordinary Differential Equations"
categories:
  - ordinary-differential-equations
weight: 10
summary: "Introduces ordinary differential equations (ODEs), their order, degree, classification, and formation from physical and geometrical situations. Covers solution techniques for first-order, first-degree ODEs—variables separable, substitution, homogeneous equations, and first-order linear differential equations—along with real-world applications including population growth, radioactive decay, Newton's law of cooling/warming, and mixture problems."
references:
  videos:
    - custom:
        title: "Differential Equation, Order and Degree"
        desc: "Differential Equation, Order, and Degree"
        url: "https://d1fiv8ydi7ukjo.cloudfront.net/manarkeni/video/af6841c0-0ef0-11ef-92ca-21bf44277a86.mp4"
    - custom:
        title: "Classification of Differential Equations"
        desc: "Classification of Differential Equations"
        url: "https://d1fiv8ydi7ukjo.cloudfront.net/manarkeni/video/d08a8e18-5597-4813-8a18-739bd68333e1.mp4"
    - custom:
        title: "Formation of Differential Equations from physical situations: Exponential and Logistic Growth Models"
        desc: "Formation of Differential Equations > Formation of Differential equations from Physical Situations"
        url: "https://d1fiv8ydi7ukjo.cloudfront.net/manarkeni/video/494b90f0-dd61-11ef-be0a-11cb96653d40.mp4"
    - custom:
        title: "Formation of Differential equations from Physical Situations: Newton’s Law"
        desc: "Formation of Differential Equations > Formation of Differential equations from Physical Situations"
        url: "https://d1fiv8ydi7ukjo.cloudfront.net/manarkeni/video/1278adf0-e3b1-11ef-84c5-b12d7df4831e.mp4"
    - custom:
        title: "Formation of differential equation from physical situations - Population growth model"
        desc: "Formation of Differential Equations > Formation of Differential equations from Physical Situations"
        url: "https://d1fiv8ydi7ukjo.cloudfront.net/manarkeni/video/9f66dd70-e7aa-11ef-85a8-bf6edb0d9697.mp4"
    - custom:
        title: "Formation of Differential Equations from Geometrical Problems"
        desc: "Formation of Differential Equations > Formation of Differential Equations from Geometrical Problems"
        url: "https://d1fiv8ydi7ukjo.cloudfront.net/manarkeni/video/cede1930-ce67-11ef-bbbb-f75e0f858dd6.mp4"
    - custom:
        title: "Solution of Ordinary Differential Equations"
        desc: "Solution of Ordinary Differential Equations"
        url: "https://d1fiv8ydi7ukjo.cloudfront.net/manarkeni/video/3918cb30-ecc6-11ee-a288-531c803f468a.mp4"
    - custom:
        title: "Solution of First Order and First Degree Diffferential Equations- Variable Separable Method and Substitution Method"
        desc: "Solution of First Order and First Degree Differential Equations > Variables Separable Method"
        url: "https://d1fiv8ydi7ukjo.cloudfront.net/manarkeni/video/0ef8fa20-e526-11ee-ace6-5b49a8816503.mp4"
    - custom:
        title: "Homogeneous Form or Homogeneous Differential Equation"
        desc: "Solution of First Order and First Degree Differential Equations > Homogeneous Form or Homogeneous Differential Equation"
        url: "https://d1fiv8ydi7ukjo.cloudfront.net/manarkeni/video/dd70aa90-2047-11ef-ac4c-b75bff863c2a.mp4"
    - custom:
        title: "First Order Linear Differential Equations"
        desc: "First Order Linear Differential Equations"
        url: "https://d1fiv8ydi7ukjo.cloudfront.net/manarkeni/video/8ff89e10-e525-11ee-ab2b-27ba375311c6.mp4"
    - custom:
        title: "Applications of First Orde.r Ordinary Differential Equations: Newton’s Law of cooling/warming"
        desc: "Applications of First Order Ordinary Differential Equations > Newton’s Law of cooling/warming"
        url: "https://d1fiv8ydi7ukjo.cloudfront.net/manarkeni/video/b3b371c0-8559-11ef-a965-0331a762fcad.mp4"
    - custom:
        title: "Mixture problems"
        desc: "Applications of First Order Ordinary Differential Equations > Mixture problems"
        url: "https://d1fiv8ydi7ukjo.cloudfront.net/manarkeni/video/a8710a40-8e25-11f0-9c8d-ffc983a4e978.mp4"
    - youtube: p_di4Zn4wz4
    - youtube: C7nuJcJriWM
    - youtube: gd1FYn86P0c
    - youtube: IICR-w1jYcA
  links:
    - "[Slope Field & Differential Equations Explorer - GeoGebra](https://www.geogebra.org/m/dbCt5pZP)"
    - "[Isoclines & Direction Fields Interactive - MIT Mathlets](https://mathlets.org/mathlets/isoclines/)"
    - "[Euler's Method ODE Visualizer - MIT Mathlets](https://mathlets.org/mathlets/eulers-method/)"
    - "[Differential Equation Interactive Exploration - GeoGebra](https://www.geogebra.org/m/aan7mt6z)"
  books:
    - b1:
        title: "Calculus Volume 2 — Chapter 4: Introduction to Differential Equations"
        authors:
          - "Gilbert Strang"
          - "Edwin \"Jed\" Herman"
        publisher: "OpenStax"
        url: "https://openstax.org/books/calculus-volume-2/pages/4-introduction"
    - b2:
        title: "Notes on Diffy Qs: Differential Equations for Engineers — Chapter 1: First-Order Equations"
        authors:
          - "Jiří Lebl"
        publisher: "Oklahoma State University"
        url: "https://www.jirka.org/diffyqs/html/fo_chapter.html"
---
# Chapter 10: Ordinary Differential Equations
  
![QR Code - SIUBT](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQ6M_ZwIaKaLZSSeW6YqavyD24A_Y41mUR5Vdzjbqr4lg&s)
  
> "Mathematics is the most beautiful and most powerful creation of the human spirit"
  
## 10.1 Introduction
  
### Motivation and Early Developments
  
![Stefan Banach](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQ6M_ZwIaKaLZSSeW6YqavyD24A_Y41mUR5Vdzjbqr4lg&s)
*Stefan Banach*
  
Consider real-life situations where:
* The motion of a projectile, rocket, satellite, and planets
* The charge or current in an electric circuit
* The conduction of heat on a rod or in a slab
* The vibrations of a wire or membrane
  
are to be determined. The mathematical formulations of such problems emerge as differential equations involving derivatives (instantaneous rates of change $\frac{dy}{dx}$):
  
* (a) Rate of change of $y$ with respect to $x$ directly proportional to $y$:
  $$\frac{dy}{dx} = ky$$
* (b) Directly proportional to the product of $y^2$ and $x$:
  $$\frac{dy}{dx} = ky^2 x$$
* (c) Inversely proportional to $y$:
  $$\frac{dy}{dx} = \frac{k}{y}$$
* (d) Directly proportional to $y^2$ and inversely proportional to $\sqrt{x}$:
  $$\frac{dy}{dx} = k\frac{y^2}{\sqrt{x}}$$
  
![Johann Bernoulli (1667–1748)](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQ6M_ZwIaKaLZSSeW6YqavyD24A_Y41mUR5Vdzjbqr4lg&s)
*Johann Bernoulli (1667–1748)*
  
### Learning Objectives
  
Upon completion of this chapter, students will be able to:
* Classify differential equations
* Construct differential equations
* Find the order and degree of differential equations
* Solve differential equations using variables separable, substitution, and integrating factor methods
* Apply differential equations to real-life problems
  
## 10.2 Differential Equation, Order, and Degree
  
#### Definition 10.1
A **differential equation** is any equation which contains at least one derivative of an unknown function, either ordinary derivative or partial derivative.
  
#### Definition 10.2 (Order of a differential equation)
The **order** of a differential equation is the highest order derivative present in the differential equation.
  
#### Definition 10.3 (Degree of a differential equation)
If a differential equation is expressible in a polynomial form in its derivatives, the integral power of the highest order derivative appearing is called the **degree** of the differential equation.
* All derivatives must be free from fractional powers.
* The highest order derivative must not be an argument of a transcendental function ($\sin, \cos, \exp, \log$, etc.).
* If it cannot be expressed as a polynomial in its derivatives, the degree is **not defined**.
  
### EXERCISE 10.1
  
1. For each of the following differential equations, determine its order and degree (if it exists):
   * (i) $\frac{dy}{dx} + xy = \cot x$
   * (ii) $\left(\frac{d^3y}{dx^3}\right)^{2/3} - 3\frac{d^2y}{dx^2} + 5\frac{dy}{dx} + 4 = 0$
   * (iii) $\left(\frac{d^2y}{dx^2}\right)^2 + \left(\frac{dy}{dx}\right)^2 = x\sin\left(\frac{d^2y}{dx^2}\right)$
   * (iv) $\sqrt{\frac{dy}{dx}} - 4\frac{dy}{dx} - 7x = 0$
   * (v) $y\left(\frac{dy}{dx}\right) = \frac{x}{\left(\frac{dy}{dx}\right) + \left(\frac{dy}{dx}\right)^3}$
   * (vi) $x^2\frac{d^2y}{dx^2} + \left[1 + \left(\frac{dy}{dx}\right)^2\right]^{1/2} = 0$
   * (vii) $\left(\frac{d^2y}{dx^2}\right)^3 = \sqrt{1 + \frac{dy}{dx}}$
   * (viii) $\frac{d^2y}{dx^2} = xy + \cos\left(\frac{dy}{dx}\right)$
   * (ix) $\frac{d^2y}{dx^2} + 5\frac{dy}{dx} + \int y\,dx = x^3$
   * (x) $x = e^{xy\left(\frac{dy}{dx}\right)}$
  
## 10.3 Classification of Differential Equations
  
* **Ordinary Differential Equation (ODE):** Contains only ordinary derivatives with respect to a single independent variable.
* **Partial Differential Equation (PDE):** Contains partial derivatives with respect to two or more independent variables.
* **Linear ODE of order $n$:**
  $$a_n(x)y^{(n)} + a_{n-1}(x)y^{(n-1)} + \cdots + a_1(x)y' + a_0(x)y = g(x)$$
  If $g(x) = 0$, it is **homogeneous**; otherwise, **non-homogeneous**.
  
![QR Code - GHF1VIS](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQ6M_ZwIaKaLZSSeW6YqavyD24A_Y41mUR5Vdzjbqr4lg&s)
  
## 10.4 Formation of Differential Equations
  
### 10.4.1 From Physical Situations
  
* **Newton's Second Law:** $m\frac{d^2h}{dt^2} = f\left(t, h(t), \frac{dh}{dt}\right)$
* **Population Growth Model:** $\frac{dN}{dt} = rN, \; r > 0$
* **Logistic Growth Model:** $\frac{dN}{dt} = kN(L - N), \; k > 0$
  
### EXERCISE 10.2
  
1. Express each physical statement as a differential equation:
   * (i) Radium decays at a rate proportional to the amount $Q$ present.
   * (ii) The population $P$ of a city increases at a rate proportional to the product of $P$ and $(500000 - P)$.
   * (iii) Rate of change of vapour pressure $P$ with respect to temperature $T$ is proportional to $P$ and inversely proportional to $T^2$.
   * (iv) A savings amount pays $8\%$ interest per year compounded continuously, plus income from another investment at ₹400 per year.
2. A spherical raindrop evaporates at a rate proportional to its surface area. Form a differential equation for the rate of change of its radius.
  
### 10.4.2 From Geometrical Problems
  
![Fig. 10.1: Family of straight lines passing through the origin](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQ6M_ZwIaKaLZSSeW6YqavyD24A_Y41mUR5Vdzjbqr4lg&s)
*Fig. 10.1: Family of straight lines $y = mx$ passing through the origin*
  
To eliminate $n$ arbitrary constants from a family of curves, differentiate $n$ times and eliminate the constants using the resulting $n+1$ equations.
  
### EXERCISE 10.3
  
1. Find the DE of the family of: (i) all non-vertical lines, (ii) all non-horizontal lines in a plane.
2. Form the DE of all straight lines touching the circle $x^2 + y^2 = r^2$.
3. Find the DE of the family of circles passing through the origin with centres on the $x$-axis.
4. Find the DE of all parabolas with latus rectum $4a$ and axes parallel to the $x$-axis.
5. Find the DE of parabolas with vertex at $(0,-1)$ and axis along the $y$-axis.
6. Find the DE of all ellipses having foci on the $y$-axis and centre at the origin.
7. Find the DE for $y = Ae^{8x} + Be^{-8x}$.
8. Find the DE for $xy = ae^x + be^{-x} + x^2$.
  
## 10.5 Solution of Ordinary Differential Equations
  
* **General solution:** Contains as many arbitrary constants as the order of the DE.
* **Particular solution:** Obtained by assigning specific values to the arbitrary constants.
  
### EXERCISE 10.4
  
1. Show that: (i) $y = 2x^2$ satisfies $xy' = 2y$, (ii) $y = ae^x + be^{-x}$ satisfies $y'' - y = 0$.
2. Find $m$ so that $y = e^{mx}$ satisfies: (i) $y' + 2y = 0$, (ii) $y'' - 5y' + 6y = 0$.
3. The slope of the tangent to a curve at any point is $\frac{1}{4y}$ and it passes through $(2,5)$. Find its equation.
4. Show that $y = e^{-x} + mx + n$ satisfies $e^x \frac{d^2y}{dx^2} - 1 = 0$.
5. Show that $y = ax + \frac{b}{x}$ satisfies $x^2y'' + xy' - y = 0$.
6. Show that $y = ae^{-3x} + b$ satisfies $\frac{d^2y}{dx^2} + 3\frac{dy}{dx} = 0$.
7. Show that the DE of $y^2 = 2a(x + a^{2/3})$ is $\left(y^2 - 2xy\frac{dy}{dx}\right)^3 = 8\left(y\frac{dy}{dx}\right)^5$.
8. Show that $y = a\cos bx$ satisfies $\frac{d^2y}{dx^2} + b^2y = 0$.
  
## 10.6 Solution of First Order and First Degree Differential Equations
  
### 10.6.1 Variables Separable Method
  
Rewrite $f_1(x)g_1(y)\,dx + f_2(x)g_2(y)\,dy = 0$ as:
$$\int \frac{f_1(x)}{f_2(x)}\,dx = -\int \frac{g_2(y)}{g_1(y)}\,dy + C$$
  
![QR Code - U30S8](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQ6M_ZwIaKaLZSSeW6YqavyD24A_Y41mUR5Vdzjbqr4lg&s)
  
### 10.6.2 Substitution Method
  
For $\frac{dy}{dx} = f(ax + by + c)$ with $a, b \ne 0$, substitute $z = ax + by + c$ to reduce to separable form.
  
### EXERCISE 10.5
  
1. If $M\frac{dV}{dt} = F - kV$ with $V(0) = 0$, express $V$ in terms of $t$.
2. A parachute satisfies $v\frac{dv}{dx} = g\left(1 - \frac{v^2}{k^2}\right)$ with $v = 0, x = 0$ initially. Find $v$ in terms of $x$.
3. Find the curve with slope $\frac{y-1}{x^2+x}$ passing through $(1,0)$.
4. Solve:
   * (i) $\frac{dy}{dx} = \sqrt{\frac{1-y^2}{1-x^2}}$
   * (ii) $y\,dx + (1+x^2)\tan^{-1}x\,dy = 0$
   * (iii) $\sin\left(\frac{dy}{dx}\right) = a, \; y(0) = 1$
   * (iv) $\frac{dy}{dx} = e^{x+y} + x^3 e^y$
   * (v) $(e^y + 1)\cos x\,dx + e^y\sin x\,dy = 0$
   * (vi) $(y\,dx - x\,dy)\cot\left(\frac{x}{y}\right) = ny^2\,dx$
   * (vii) $\frac{dy}{dx} - x\sqrt{25-x^2} = 0$
   * (viii) $x\cos y\,dy = e^x(x\log x + 1)\,dx$
   * (ix) $\tan y\frac{dy}{dx} = \cos(x+y) + \cos(x-y)$
   * (x) $\frac{dy}{dx} = \tan^2(x+y)$
  
### 10.6.3 Homogeneous Differential Equations
  
For $\frac{dy}{dx} = g\left(\frac{y}{x}\right)$, substitute $y = vx$ ($\frac{dy}{dx} = v + x\frac{dv}{dx}$). For $\frac{dx}{dy} = g\left(\frac{x}{y}\right)$, substitute $x = vy$.
  
### EXERCISE 10.6
  
Solve:
1. $\left[x + y\cos\left(\frac{y}{x}\right)\right]dx = x\cos\left(\frac{y}{x}\right)dy$
2. $(x^3 + y^3)dy - x^2y\,dx = 0$
3. $ye^{x/y}dx = (xe^{x/y} + y)dy$
4. $2xy\,dx + (x^2 + 2y^2)dy = 0$
5. $(y^2 - 2xy)dx = (x^2 - 2xy)dy$
6. $x\frac{dy}{dx} = y - x\cos^2\left(\frac{y}{x}\right)$
7. $(1 + 3e^{y/x})dy + 3e^{y/x}\left(1 - \frac{y}{x}\right)dx = 0$, given $y(1) = 0$
8. $(x^2 + y^2)dy = xy\,dx$, given $y(1) = 1$ and $y(x_0) = e$. Find $x_0$.
  
## 10.7 First Order Linear Differential Equations
  
![QR Code - FXUJV](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQ6M_ZwIaKaLZSSeW6YqavyD24A_Y41mUR5Vdzjbqr4lg&s)
  
For $\frac{dy}{dx} + Py = Q$ (where $P, Q$ are functions of $x$ only):
$$\text{I.F.} = e^{\int P\,dx}, \qquad y\cdot(\text{I.F.}) = \int Q\cdot(\text{I.F.})\,dx + C$$
  
For $\frac{dx}{dy} + Px = Q$ (where $P, Q$ are functions of $y$ only):
$$\text{I.F.} = e^{\int P\,dy}, \qquad x\cdot(\text{I.F.}) = \int Q\cdot(\text{I.F.})\,dy + C$$
  
### EXERCISE 10.7
  
Solve:
1. $\cos x\frac{dy}{dx} + y\sin x = 1$
2. $(1 - x^2)\frac{dy}{dx} - xy = 1$
3. $\frac{dy}{dx} + \frac{y}{x} = \sin x$
4. $(x^2 + 1)\frac{dy}{dx} + 2xy = \sqrt{x^2 + 4}$
5. $(2x - 10y^3)dy + y\,dx = 0$
6. $x\sin x\frac{dy}{dx} + (x\cos x + \sin x)y = \sin x$
7. $(y - e^{\sin^{-1}x})\frac{dx}{dy} + \sqrt{1-x^2} = 0$
8. $\frac{dy}{dx} + \frac{y}{(1-x)\sqrt{x}} = 1 - \sqrt{x}$
9. $(1 + x + xy^2)\frac{dy}{dx} + (y + y^3) = 0$
10. $\frac{dy}{dx} + \frac{y}{x\log x} = \frac{\sin 2x}{\log x}$
11. $(x + a)\frac{dy}{dx} - 2y = (x + a)^4$
12. $\frac{dy}{dx} = \frac{\sin^2 x}{1+x^3} - \frac{3x^2}{1+x^3}y$
13. $x\frac{dy}{dx} + y = x\log x$
14. $x\frac{dy}{dx} + 2y - x^2\log x = 0$
15. $\frac{dy}{dx} + \frac{3y}{x} = \frac{1}{x^2}$, given $y(1) = 2$
  
## 10.8 Applications of First Order Ordinary Differential Equations
  
* **Population Growth:** $\frac{dx}{dt} = kx \implies x(t) = Ce^{kt}$ ($k > 0$)
* **Radioactive Decay:** $\frac{dA}{dt} = kA \implies A(t) = Ce^{kt}$ ($k < 0$)
* **Newton's Law of Cooling/Warming:** $\frac{dT}{dt} = k(T - T_m)$ ($k < 0$)
* **Mixture Problems:** $\frac{dx}{dt} = \text{IN} - \text{OUT}$
  
![Fig. 10.2: Single tank mixture problem](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQ6M_ZwIaKaLZSSeW6YqavyD24A_Y41mUR5Vdzjbqr4lg&s)
*Fig. 10.2: Single tank mixture model (input / output)*
  
### EXERCISE 10.8
  
1. Bacteria triples in 5 hours. How many will be present after 10 hours?
2. City population grows from 3,00,000 to 4,00,000 in 40 years. Find population at any time $t$.
3. Solve $E = Ri + L\frac{di}{dt}$ when $E = 0$.
4. A motor boat at $10\text{ m/s}$ is shut off; retardation equals velocity. Find velocity after 2 seconds.
5. ₹10,000 deposited at $5\%$ compounded continuously. Find amount after 18 months.
6. $10\%$ of radioactive nuclei decay in 100 years. What percentage remains after 1000 years?
7. Water at $100^\circ\text{C}$ cools to $80^\circ\text{C}$ in 10 min in a $25^\circ\text{C}$ room. Find: (i) temperature after 20 min, (ii) time to reach $40^\circ\text{C}$.
8. Coffee at $180^\circ\text{F}$ (10:00 AM) cools to $160^\circ\text{F}$ in 10 min in a $70^\circ\text{F}$ room. Find: (i) temperature at 10:15 AM, (ii) time interval when temperature is between $130^\circ\text{F}$ and $140^\circ\text{F}$.
9. Boiling water ($100^\circ\text{C}$) drops to $80^\circ\text{C}$ in 5 min and $65^\circ\text{C}$ in another 5 min. Find room temperature.
10. Tank with 50 L pure water receives brine (2 g/L) at 3 L/min and drains at the same rate. Find salt at any time $t > 0$.
  
## EXERCISE 10.9 (Multiple Choice Questions)
  
![QR Code - FL6EV](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQ6M_ZwIaKaLZSSeW6YqavyD24A_Y41mUR5Vdzjbqr4lg&s)
  
1. Order and degree of $\frac{d^2y}{dx^2} + \left(\frac{dy}{dx}\right)^{1/3} + x^{1/4} = 0$: (1) 2, 3 (2) 3, 3 (3) 2, 6 (4) 2, 4
2. DE of $y = A\cos(x + B)$: (1) $y'' - y = 0$ (2) $y'' + y = 0$ (3) $y'' = 0$ (4) $x'' = 0$
3. Order and degree of $\sqrt{\sin x}(dx + dy) = \sqrt{\cos x}(dx - dy)$: (1) 1, 2 (2) 2, 2 (3) 1, 1 (4) 2, 1
4. Order of DE of all circles with centre $(h,k)$ and radius $a$: (1) 2 (2) 3 (3) 4 (4) 1
5. DE of $y = Ae^x + Be^{-x}$: (1) $y'' + y = 0$ (2) $y'' - y = 0$ (3) $y' + y = 0$ (4) $y' - y = 0$
6. General solution of $\frac{dy}{dx} = \frac{y}{x}$: (1) $xy = k$ (2) $y = k\log x$ (3) $y = kx$ (4) $\log y = kx$
7. Solution of $2x\frac{dy}{dx} - y = 3$ represents: (1) straight lines (2) circles (3) parabola (4) ellipse
8. Solution of $\frac{dy}{dx} + p(x)y = 0$: (1) $y = ce^{\int p\,dx}$ (2) $y = ce^{-\int p\,dx}$ (3) $x = ce^{-\int p\,dy}$ (4) $x = ce^{\int p\,dy}$
9. I.F. of $\frac{dy}{dx} + y = \frac{1+y}{x}$: (1) $\frac{x}{e^x}$ (2) $\frac{e^x}{x}$ (3) $xe^x$ (4) $e^x$
10. If I.F. of $y' + P(x)y = Q(x)$ is $x$, then $P(x)$ is: (1) $x$ (2) $\frac{x^2}{2}$ (3) $\frac{1}{x}$ (4) $\frac{1}{x^2}$
11. Degree of $y(x) = 1 + y' + \frac{(y')^2}{2!} + \frac{(y')^3}{3!} + \cdots$: (1) 2 (2) 3 (3) 1 (4) 4
12. If $p, q$ are order and degree of $y\frac{dy}{dx} + x^3\frac{d^2y}{dx^2} + xy = \cos x$: (1) $p < q$ (2) $p = q$ (3) $p > q$ (4) $p$ exists, $q$ does not
13. Solution of $\frac{dy}{dx} + \frac{1}{\sqrt{1-x^2}} = 0$: (1) $y + \sin^{-1}x = C$ (2) $x + \sin^{-1}y = 0$ (3) $y^2 + 2\sin^{-1}x = C$ (4) $x^2 + 2\sin^{-1}y = 0$
14. Solution of $\frac{dy}{dx} = 2xy$: (1) $y = Ce^{x^2}$ (2) $y = 2x^2 + C$ (3) $y = Ce^{-x^2} + C$ (4) $y = x^2 + C$
15. General solution of $\log\left(\frac{dy}{dx}\right) = x + y$: (1) $e^x + e^y = C$ (2) $e^x + e^{-y} = C$ (3) $e^{-x} + e^y = C$ (4) $e^{-x} + e^{-y} = C$
16. Solution of $\frac{dy}{dx} = 2^{y-x}$: (1) $2^x + 2^y = C$ (2) $2^x - 2^y = C$ (3) $2^{-x} - 2^{-y} = C$ (4) $x + y = C$
17. Solution of $\frac{dy}{dx} = \frac{y}{x} + \frac{\phi(y/x)}{\phi'(y/x)}$: (1) $x\phi(y/x) = k$ (2) $\phi(y/x) = kx$ (3) $y\phi(y/x) = k$ (4) $\phi(y/x) = ky$
18. If $\sin x$ is the I.F. of $y' + Py = Q$, then $P$ is: (1) $\log\sin x$ (2) $\cos x$ (3) $\tan x$ (4) $\cot x$
19. Arbitrary constants in general solutions of order $n$ and $n+1$: (1) $n-1, n$ (2) $n, n+1$ (3) $n+1, n+2$ (4) $n+1, n$
20. Arbitrary constants in a particular solution of a 3rd-order DE: (1) 3 (2) 2 (3) 1 (4) 0
21. I.F. of $\frac{dy}{dx} = \frac{x+y+1}{x+1}$: (1) $\frac{1}{x+1}$ (2) $x+1$ (3) $\frac{1}{\sqrt{x+1}}$ (4) $\sqrt{x+1}$
22. Population growth model solution: (1) $P = Ce^{kt}$ (2) $P = Ce^{-kt}$ (3) $P = Ckt$ (4) $P = C$
23. Evaporation/decay model solution: (1) $P = Ce^{kt}$ (2) $P = Ce^{-kt}$ (3) $P = Ckt$ (4) $Pt = C$
24. If $\frac{dy}{dx} = \frac{ax+3}{2y+f}$ represents a circle, then $a =$ (1) 2 (2) $-2$ (3) 1 (4) $-1$
25. Slope is $\frac{dy}{dx} = 3x^2$ passing through $(-1, 1)$: (1) $y = x^3 + 2$ (2) $y = 3x^2 + 4$ (3) $y = 3x^3 + 4$ (4) $y = x^3 + 5$
  
## ICT Corner
  
![QR Code - Z3459](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQ6M_ZwIaKaLZSSeW6YqavyD24A_Y41mUR5Vdzjbqr4lg&s)
  
Open the browser, type the URL `https://ggbm.at/dy9kwgbt` (or scan the QR code). GeoGebra workbook named **"12th Standard Mathematics Vol-2"** will open. Click on **"Ordinary Differential Equations"** and explore all worksheets.