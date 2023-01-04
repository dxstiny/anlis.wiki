Disclaimer: Most of the examples/exercises below were created by Josef E. Bürgler & Joachim Wirth for the Lucerne University of Applied Sciences & Arts ([HSLU](https://www.hslu.ch/)). Some of these are in turn from [Hughes-Hallet et al., Calculus, 6th Ed., Wiley](https://www.wiley.com/en-us/Calculus%3A+Single+and+Multivariable%2C+6th+Edition-p-9781118547854).
I hope I am not infringing any copyright - if you think I am, please let me know.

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

(a) $\displaystyle 2 + {3 \over 2} + ...$

(b) $\displaystyle 1 - 0.01 - ...$

(c) $\displaystyle {1 \over 3} + {2 \over 9} + ...$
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
## Differentials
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

## Differentials #2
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
(a) $\displaystyle f(x) = x^3 + x$ in $[0, 1]$

(b) $\displaystyle f(x) = e^x cos(x)$
```py
import sympy as sp

x = sp.Symbol("x")
f = x**3 + x
f.integrate((x, 0, 1))
```
$\displaystyle 3 \over 4$
```py
import sympy as sp

x = sp.Symbol("x")
f = sp.exp(x) * sp.cos(x)
f.integrate(x)
```
$\displaystyle {e^x sin(x) \over 2} + {e^x cos(x) \over 2}$
## Approximation
### Trapezodial Rule
Use the trapezoidal rule to calculate the following integral with the given number of subintervals. What is the minimum number of subintervals to obtain an accuracy of 8 digits (after the decimal point)?
$$\displaystyle \int_{2}^{-1} e^{-x^2}dx, n = (32, 64, 128, ...)$$
```py
import sympy as sp
from anlis.integral import trapezoidalRule

x = sp.Symbol("x")
f = sp.exp(-x**2)
a, b = -1, 2

correct = f.integrate((x, a, b))

n = 32
while True:
    approx = trapezoidalRule(f, a, b, n)
    eps = abs(approx - correct)
    print(n, approx, float(eps))
    if eps < 5e-9:
        break
    if n > 1e4:
        print("Too many iterations")
        break
    n *= 2

n, approx
```
```sh
32 1.628312899375075 0.000592624199773643
64 1.6287573823717132 0.0001481412031355138
128 1.628868489202797 3.7034372051784487e-05
256 1.6288962650398937 9.258534954996052e-06
512 1.6289032089447377 2.314630110981527e-06
1024 1.6289049449175454 5.786573032555552e-07
2048 1.628905378910543 1.4466430571612107e-07
4096 1.628905487408768 3.6166080645146793e-08
8192 1.6289055145333293 9.041519381399611e-09
16384 1.6289055213144663 2.26038239613189e-09
(16384, 1.6289055213144663)
```
### Simpson's Rule
Now use Simpson's rule for the previous task
```py
import sympy as sp
from anlis.integral import simpsonsRule

x = sp.Symbol("x")
f = sp.exp(-x**2)
a, b = -1, 2

correct = f.integrate((x, a, b))

n = 32
while True:
    approx = simpsonsRule(f, a, b, n)
    eps = abs(approx - correct)
    print(n, approx, float(eps))
    if eps < 5e-9:
        break
    if n > 1e4:
        print("Too many iterations")
        break
    n *= 2

n, approx
```
```sh
32 1.6289058391715252 3.1559667649962223e-07
64 1.6289055433705921 1.9795743418497123e-08
128 1.6289055248131583 1.23830960664719e-09
(128, 1.6289055248131583)
```
## Arc Length
Calculate the arc length of the curve $\displaystyle y=\sqrt{x^3}$ from $x = 0$ to $x = 5$.
```py
import sympy as sp
from anlis.integral import arcLength

x = sp.Symbol("x")
f = x**(3/2)
arcLength(f, 0, 5)
```
$\displaystyle 12.4074074074074$
### In Polar Coordinates (Archimedean Spiral)
Find the arc length of the Archimedean spirals.

(a) $\displaystyle r=\phi$ from $\phi = 0$ to $\phi = 1$

(b) $\displaystyle r=e^{\phi}$ from $\phi = 0$ to $\phi = ln(2)$
```py
import sympy as sp
from anlis.integral import archimedeanSpiralLength
from IPython.display import display

phi = sp.Symbol("phi")

display( archimedeanSpiralLength(0, 1), archimedeanSpiralLength(0, sp.ln(2), sp.exp(phi)) )
```
$\displaystyle {log(1 + \sqrt{2}) \over 2} + {\sqrt{2} \over 2}$

$\displaystyle \sqrt{2}$
# Power- and Taylor Series
## Radius of Convergence
Determine the radius of convergence of the following series:
$$\displaystyle\sum_{k=0}^{\infty} { 5^{k+2} \over k+3 } x^{k+2}$$
```py
import sympy as sp
from anlis.series.power import determine
from anlis.convergence import radiusOfConvergence

x, k = sp.symbols("x k")
f = 5**(k+2) / (k + 3) * x**(k+2)

ak = determine(f, x, k)

radiusOfConvergence(ak, k)
```
$\displaystyle 1 \over 5$
## Taylor Series
Approximate the function $\displaystyle f(x) = cos(x)$ in the interval $[-1, 1]$ by a suitable Taylor polynomial with development point $\displaystyle x_0 = 0$ in such a way that the error is smaller than $\epsilon = 0.0005$.
```py
import sympy as sp
from anlis.series.taylor import TnMin

x = sp.Symbol("x")
f = sp.cos(x)

I = (-1, 1)

TnMin(f, 0, *I, 5e-4)
```
```sh
6
```
To verify, we can also plot the approximation:
```py
import sympy as sp
from anlis.series.taylor import taylorPlot

x = sp.Symbol("x")
f = sp.cos(x)

taylorPlot(f, 0, 6, (-1, 1))
```
![image](https://user-images.githubusercontent.com/48208462/210357172-d7208ac7-fc32-4ab9-af9f-2e0bd983bad1.png)
# Multidimensional Calculus
## Plotting Contour Lines
Draw the contour lines of the function $\displaystyle f(x, y) = 2x + 3y +1$ in the rectangle $[0, 6] x [-3, 3]$.
```py
import matplotlib.pyplot as plt
import sympy as sp
from anlis.multidimensional.contour import contourPlot

x, y = sp.symbols("x y")
f = 2*x + 3*y + 1
plt.contour( *contourPlot(f, xmin = 0, xmax = 6, ymin = -3, ymax = 3) )
```
![image](https://user-images.githubusercontent.com/48208462/210357402-3808ba9f-2731-47a6-a1fa-d75087b850c3.png)

Draw the contour lines of the function $\displaystyle f(x, y) = \sqrt{x^2 + y^2}$ in the rectangle $[-3, 3]^2$.
```py
import matplotlib.pyplot as plt
import sympy as sp
from anlis.multidimensional.contour import contourPlot

x, y = sp.symbols("x y")
f = sp.sqrt(x**2 + y**2)
plt.contour( *contourPlot(f, xmin = -3, xmax = 3, ymin = -3, ymax = 3, count = 50) )
```
![image](https://user-images.githubusercontent.com/48208462/210357606-b7f5b6dd-7eaa-4d8e-99da-4ade4a1be23d.png)

## Partial Derivatives
Determine $\displaystyle V_r$ if $\displaystyle V = {1 \over 3} \pi r^2 h$.
```py
import sympy as sp
from anlis.multidimensional.derivative import partialDerivative

r, h = sp.symbols("r h")
V = 1/3 * sp.pi * r**2 * h

partialDerivative(V, r)
```
$\displaystyle 0.666666666666667 \pi h r$
## Gradients
Determine the gradient of the function $\displaystyle xe^x$.
```py
import sympy as sp
from anlis.multidimensional.derivative import gradient

x, y = sp.symbols("x y")
f = x * sp.exp(y)

gradient(f, x, y)
```
```sh
(exp(y), x*exp(y))
```

## Directional Derivative
Determine the directional derivative of the function $\displaystyle f(x, y) = x^2 + y^2$ at the point $\displaystyle \vec{x_0}=(1, 0)^T$ in the direction of $\displaystyle \vec{e}=(1,1)^T$.
```py
import sympy as sp
from anlis.multidimensional.derivative import directionalDerivative

x, y = sp.symbols("x y")
f = x**2 + y**2

x0 = (1, 0)
e = (1, 1)

directionalDerivative(f, x0, e, x, y)
```
$\displaystyle \sqrt{2}$

## Total Differential
Given the function $\displaystyle g(u, v) = u^2 + uv$:

(a) Find the total differential

(b) Estimate the change in g when $(u, v)$ is changed from $(1, 2)$ to $(1.2, 2.1)$.
```py
import sympy as sp
from anlis.multidimensional.differential import totalDifferential, absoluteDifferential
from IPython.display import display

u, v = sp.symbols("u v")
du, dv = sp.symbols("du dv")
g = u**2 + u*v

x0 = (1, 2)
x1 = (1.2, 2.1)

dg = totalDifferential(g, (du, dv), u, v) # (a)

change = dg.subs({u: x0[0], v: x0[1], du: x1[0] - x0[0], dv: x1[1] - x0[1]}) # (b)
# or
change = absoluteDifferential(g, x0, (x1[0] - x0[0], x1[1] - x0[1]), u, v) # (b)

display(dg, change)
```
$\displaystyle du \left(2 u + v\right) + dv u$

$0.9$

## Linearisation
From a differentiable function $f(x, y)$ we know $\displaystyle f(1, 3) = 7$ and $\displaystyle \nabla f(1, 3) = [2, -5]^T$. What is the equation of the tangent plane to the graph $f$ at the point $\displaystyle (1, 3, f(1, 3))$?
```py
import sympy as sp
from anlis.multidimensional.contour import contourTangent

x, y, z = sp.symbols('x y z')

gradient = ( 2 + 0 * x,
            -5 + 0 * y,
            -1 + 0 * z)

x0 = (1, 3, 7)

contourTangent(gradient, x0, (x, y, z))
```
$\displaystyle 2x−5y−z+20$

## Newton-Raphson Method
Using the Netwon-Raphson method, solve the non-linear system of equations:

$$\displaystyle x-y+1 = 0$$

$$\displaystyle x^2-y-1 = 0$$
```py
import sympy as sp
from anlis.multidimensional.derivative import newtonRaphson

x, y = sp.symbols('x y')
F = ( x - y + 1, x**2 - y -1 )
x0 = (1, 1)

x, y = newtonRaphson(F, (x, y), x0)

float(x), float(y)
```
```sh
(2.0, 3.0)
```

## Partial Composite Derivative
Determine $\displastyle {dz \over dt}$ using the chain rule if:

$$\displaystyle z = xy^2$$

$$\displaystyle x = e^{-t}$$

$$\displaystyle y = sin(t)$$
```py
import sympy as sp
from anlis.multidimensional.derivative import partialCompositeDerivative

x, y, t = sp.symbols('x y t')

z = x * y ** 2
fx = sp.Eq(x, sp.exp(-t))
fy = sp.Eq(y, sp.sin(t))

partialCompositeDerivative(z, (fx, fy), t)
```
$\displaystyle e^{-t}*sin(t)**2$

## Critical Points
> :warning: **In this example, ANLIS fails to find the critical points!**
>
> (Because the solver has some issues with the root)

Determine the critical points of:

$$\displaystyle f: \mathbb{R} \to \mathbb{R}^2, (x, y) \mapsto f(x, y) = -\sqrt{x^2 - y^2}$$
```py
import sympy as sp
from anlis.multidimensional.criticalPoints import criticalPoints

x, y = sp.symbols('x y')
f = -sp.sqrt(x**2 + y**2)

criticalPoints(f, x, y)
```
```sh
Warning: sqrt in gradient. There may be more critical points.
Critical points are where the gradient is zero or undefined
Gradient:  (-x/sqrt(x**2 + y**2), -y/sqrt(x**2 + y**2))

[]
```

> It works however in this example:

Determine the critical points of:

$$\displaystyle f: \mathbb{R} \to \mathbb{R}^2, (x, y) \mapsto f(x, y) = x^2 - y^2$$

```py
import sympy as sp
from anlis.multidimensional.criticalPoints import criticalPoints

x, y = sp.symbols('x y')
f = x**2 - y**2

criticalPoints(f, x, y)
```
```sh
[{x: 0, y: 0}]
```

## Partial Derivatives of higher Orders
For $\displaystyle f(x, y) = ysin(x) - xsin(y)$, verify that $\displaystyle h_{xyy}$, $\displaystyle h_{yxy}$, $\displaystyle h_{yyx}$ are identical.
```py
import sympy as sp
from anlis.multidimensional.derivative import partialDerivativeN

x, y = sp.symbols('x y')
f = y * sp.sin(x) - x * sp.sin(y)

partialDerivativeN(f, (x, y, y)), partialDerivativeN(f, (y, x, y)), partialDerivativeN(f, (y, y, x))
```
```sh
(sin(y), sin(y), sin(y))
```

## Classification of Critical Points
Determine and classify the critical points of $\displaystyle f(x, y) = 2x^2 -3xy + 8y^2 + x - y$. Draw the contour plot of $f$ and show that the local extremum is a global one.
```py
import sympy as sp
import matplotlib.pyplot as plt
from anlis.multidimensional.criticalPoints import criticalPoints, maxima, minima
from anlis.multidimensional.contour import contourPlot

x, y = sp.symbols('x y')
f = 2*x**2 - 3*x*y + 8*y**2 + x - y


plt.contour(*contourPlot(f))
criticalPoints(f, x, y), maxima(f, x, y), minima(f, x, y)
```
```sh
([{x: -13/55, y: 1/55}], [], [{x: -13/55, y: 1/55}])
```
![image](https://user-images.githubusercontent.com/48208462/210361705-a30fe4a2-94df-45ea-8ed3-a067cf99a04b.png)

## Plotting Contour Lines of 3D-functions
$$\displaystyle f(x, y) = 2x^2 -3xy + 8y^2 + x - y$$
```py
import sympy as sp
from anlis.multidimensional.contour import contourPlot3d, View

x, y = sp.symbols('x y')
f = 2*x**2 - 3*x*y + 8*y**2 + x - y

contourPlot3d(f, x, y, count = 100)
contourPlot3d(f, x, y, count = 100, view = View.front())
```
![image](https://user-images.githubusercontent.com/48208462/210361784-538423c9-a138-4098-b823-38aa689352f1.png)
![image](https://user-images.githubusercontent.com/48208462/210361800-31a8ded2-cb58-41c3-8297-fe6ca336f181.png)
