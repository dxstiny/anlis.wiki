# Sequences and Series
## Arithmetic Sequences
From an arithmetic sequence we know $a_{22} = 489$ and $a_{51} = 1127$. What is $a_{53}$?
```py
import sympy as sp
from anlis.series.arithmetic import fromElements

series = fromElements({ 22: 489, 51: 1127 })
series.subs(sp.Symbol("n"), 53) # insert 53 for n
```
$1171.0$
## Geometric Sequences
From a geometric sequence we know $c_6 = 7290$ and $c_9 = -196'830$. What is $c_4$?
```py
import sympy as sp
from anlis.series.geometric import fromElements

series = fromElements({ 6: 7290, 9: -196_830 })
series.subs(sp.Symbol("n"), 4) # insert 4 for n
```
$810.0$
## Limits of Sequences
Consider the sequence $\displaystyle a_n = {1-(-1)^n \over n}$. Write down the first 5 elements of this sequence.
```py
import sympy as sp
from anlis.series import seriesPlot

n = sp.Symbol("n")
a_n = (1 - (-1)**n) / n

# we can use sympy to find the first five terms
for i in range(1, 6):
    print(f"a_{i} = {a_n.subs(n, i)}")

# we can also plot the first 10 terms
seriesPlot(a_n, 10)
```
```sh
a_1 = 2
a_2 = 0
a_3 = 2/3
a_4 = 0
a_5 = 2/5
```
![image](https://user-images.githubusercontent.com/48208462/210174860-c59118bb-f3d6-4b69-9001-15ed04a29aa5.png)
## Geometric Series
Determine the sums of the following geometric series:

(a) $\displaystyle 2 + {3 \over 2} + ...$ (b) $\displaystyle 1 - 0.01 - ...$ (c) $\displaystyle {1 \over 3} + {2 \over 9} + ...$
```py
import sympy as sp
from anlis.series.geometric import geometricSum

geometricSum(2, 3/2), geometricSum(1, -0.01), geometricSum(1/3, 2/9)
```
```sh
(8.00000000000000, 0.990099009900990, 1.00000000000000)
```
## Ratio Test
Investigate whether the following series converge or diverge

(a) $\displaystyle1 + {1 \over 2^2} + {1 \over 2^4} + {1 \over 2^6} + ...$
(b) $\displaystyle\sum_{k=0}^{\infty} {3^k \over k!}$
(c) $\displaystyle\sum_{k=0}^{\infty} {4^k \over k^2}$
```py
import sympy as sp
from anlis.convergence import ratioTest
from anlis.series.geometric import fromElements

k = sp.Symbol("k")
an1 = fromElements({ 1: 1, 2: 1 /2**2 }, k)
an2 = 3**k / sp.factorial(k)
an3 = 4**k / k**2

ratioTest(an1), ratioTest(an2), ratioTest(an3)
```
```sh
(converges to 1/4 (~0.25), converges to 0 (~0.0), diverges)
```
# Limits and Continuity
## Continuous Functions
Are the functions continuous in the interval [-1, 1]?

(a) $\displaystyle {1 \over x-2}$
(b) $\displaystyle 2x + x^{2/3}$
(c) $\displaystyle {e^x \over e^x - 1}$
```py
import sympy as sp
from anlis.polynomial import isContinuous

x = sp.Symbol("x")
f1 = 1 / (x - 2)
f2 = 2*x + x**(2/3)
f3 = sp.exp(x) / (sp.exp(x) - 1)

interval = (-1, 1)

isContinuous(f1, interval), isContinuous(f2, interval), isContinuous(f3, interval)
```
```sh
(True, True, False)
```

# Differential Calculus
## Finding the Roots with Newton-Raphson
Solve the equation using Newton's method with the different starting values 0.904, 0.905, 0.906, 1.00.
$$\displaystyle g(x) = sin(x) - {2 \over 3} x$$
```py
import sympy as sp
from anlis.derivative import newtonRaphson

x = sp.Symbol("x")
g = sp.sin(x) - 2/3*x

newtonRaphson(g, 0.904), newtonRaphson(g, 0.905), newtonRaphson(g, 0.906), newtonRaphson(g, 1)
```
```sh
(-1.495781568222099, -1.495781568222099, 0.0, 1.495781568222099)
```
## One-Sided Derivatives
Given the piecewise-defined function

$$\displaystyle f(x) =
  \begin{cases} 
      \hfill 5 \hfill & \text{ for x < 0} \\
      \hfill x^2 + 5 \hfill & \text{ for x $\in$ [0, 2]} \\
      \hfill 0.5x + 8 \hfill & \text{ for x > 2} \\
  \end{cases}$$

Determine the one-sided derivatives at the points x = 0, x = 2. At which points does the derivative exist?

```py
import sympy as sp
from anlis.derivative import oneSidedDerivative, existsDerivative

x = sp.Symbol("x")
f = x - x + 5 # constant function f(x) = 5, x-x to make it a sympy function (didn't find a better way)
g = x**2 + 5
h = 0.5*x + 8

import sympy as sp
from anlis.derivative import oneSidedDerivative

x = sp.Symbol("x")
f = x - x + 5 # constant function f(x) = 5, x-x to make it a sympy function (didn't find a better way)
g = x**2 + 5
h = 0.5*x + 8

oneSidedDerivative(f, 0, "-"), oneSidedDerivative(g, 0),\
    oneSidedDerivative(g, 2, "-"), oneSidedDerivative(h, 2, "-")
```
```sh
(0, 0, 4, 0.500000000000000)
```
## Differential
Imagine that you want to determine the mass of a spherical sculpture made of granite (spec. weight $\displaystyle \rho = 2900 {kg \over m^3}$). You have a flexible measuring tape and measure the circumference $U = 3m$ with an accuracy of $\Delta U = \pm 3cm$.
You do not have a scale with you to calculate the weight. The trailer on which you want to load the sculpture may carry a maximum load of 1500kg, from which 150kg must already be deducted for fastening material. Can you load the sculpture onto the trailer?
Calculate the mass of the sculpture including possible measurement errors.
```py
import sympy as sp
from anlis.differential import absoluteDifferential, relativeDifferential

U = sp.Symbol("U")
r = U / (2*sp.pi) # U = 2*pi*r
V = 4/3 * sp.pi * r**3
density = 2900 # kg/m^3
m = density*V

U0 = 3 # m
dU = 0.03 # m

dm = absoluteDifferential(m, (U, U0), dU)
m0 = m.subs(U, U0)
mMin, mMax = float(m0 - dm), float(m0 + dm)

print( mMin, mMax, relativeDifferential(m, (U, 3), 0.03) )
```
```sh
1282.5742031365326 1361.9086899284832 0.0300000000000000
```
$1362kg > 1500kg - 150kg = 1350kg$.

## Differential #2
Let's assume you have no way of taking the root (i.e. neither a calculator nor a computer). You still want to calculate V15 to three decimal places.
Use differentials to get an approximation.
```py
import sympy as sp
from anlis.differential import absoluteDifferential

x = sp.Symbol("x")
f = sp.sqrt(x)

x0 = 16
dx = -1

f0 = 4 # f(x0) = sqrt(16) = 4
df = absoluteDifferential(f, (x, x0), dx)

print( float(f0 + df), float(f.subs(x, x0 + dx)) )
```
```sh
3.875 3.872983346207417
```
## Local (Relative) Extrema
Which critical points are local minima or local maxima?
$$f(x) = x^3 - 9x^2 - 48x + 52$$
```py
import sympy as sp
from anlis.criticalPoints import criticalPoints, minima, maxima

x = sp.Symbol("x")
f = x**3 - 9*x**2 - 48*x + 52

criticalPoints(f, x), minima(f, x), maxima(f, x)
```
```sh
([{x: -2}, {x: 8}], [{x: 8}], [{x: -2}])
```
## Curvature
Determine the curvature of the parabola $\displaystyle y = ax^2 (a > 0)$ at the point $(0, 0)$. Determine the centre circle of the circle of curvature for this point.
```py
import sympy as sp
from anlis.derivative import curvature, centreOfCurvature

a, x = sp.symbols("a x")
f = a * x**2

mx, my = centreOfCurvature(f, x)

curvature(f).subs(x, 0), mx.subs(x, 0), my.subs(x, 0)
```
```sh
(2*a, 0, 1/(2*a))
```
## Curve Discussion
Prove that $\displaystyle y = {-2 \over 3} x^3 + 2x^2 - 2x + 2$ has a saddle point at the point $\displaystyle x_0 = 1$.
```py
import sympy as sp
from anlis.criticalPoints import turningPoints, saddlePoints

x = sp.Symbol("x")
f = -2/3 * x**3 + 2*x**2 - 2*x + 2

turningPoints(f, x), saddlePoints(f, x)
```
```sh
([{x: 1.00000000000000}], [{x: 1.00000000000000}])
```
## Curve Discussion #2
Find turning and saddle points.
$$\displaystyle y(x) = { -5x^2 + 5 \over x^3 }$$
```py
import sympy as sp
from anlis.criticalPoints import turningPoints, saddlePoints

x = sp.Symbol("x")
f = (-5*x**2 + 5) / x**3

turningPoints(f, x), saddlePoints(f, x)
```
```sh
([-sqrt(6), sqrt(6)], [])
```
# Integral Calculus
## Basic Integrals with SymPy
Determine the integrals of the functions.
$\displaystyle (a) f(x) = x^3 + x$ in [0, 1]
$\displaystyle (b) f(x) = e^x cos(x)
```py
import sympy as sp

x = sp.Symbol("x")
f = x**3 + x
f.integrate((x, 0, 1))
```
$3 \over 4$
```py
import sympy as sp

x = sp.Symbol("x")
f = sp.exp(x) * sp.cos(x)
f.integrate(x)
```
${e^x sin(x) \over 2} + {e^x cos(x) \over 2}$
# Power- and Taylor Series
# Multidimensional Calculus