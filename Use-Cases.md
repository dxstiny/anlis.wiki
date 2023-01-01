# Sequences and Series
## Arithmetic Sequences
### From an arithmetic sequence we know $a_{22} = 489$ and $a_{51} = 1127$. What is $a_{53}$?
```py
import sympy as sp
from anlis.series.arithmetic import fromElements

series = fromElements({ 22: 489, 51: 1127 })
series.subs(sp.Symbol("n"), 53)
```
$1171.0$
## Geometric Sequences
### From a geometric sequence we know $c_6 = 7290$ and $c_9 = -196'830$. What is $c_4$?
```py
import sympy as sp
from anlis.series.geometric import fromElements

series = fromElements({ 6: 7290, 9: -196_830 })
series.subs(sp.Symbol("n"), 4)
```
$810.0$
# Limits and Continuity
# Differential Calculus
# Integral Calculus
# Power- and Taylor Series
# Multidimensional Calculus