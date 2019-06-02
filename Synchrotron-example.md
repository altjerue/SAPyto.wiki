This is a test to produce synchrotron emissivity, self-absorption and intensity from an emitting blob

```python
import matplotlib as mpl
mpl.use('Qt5Agg')
import matplotlib.pyplot as plt
import numpy as np
import SAPyto.magnetobrem as mbs
import SAPyto.blob as blob

# Power law function
def PowerLaw(g, Q0, g1, g2, q):
    if type(g) == float:
        if g <= g1 or g >= g2:
            return 1e-200
        else:
            return Q0 * np.power(g, -q)
    else:

        pwl = np.piecewise(g,
                           [g<g1, (g>=g1) & (g<=g2), g>g2],
                           [lambda x: 1e-200,
                            lambda x: Q0 * np.power(x, -q),
                            lambda x: 1e-200])
        
        return pwl

# Plotting
fig, ax = plt.subplots()
ax.set_xscale('log')
ax.set_yscale('log')

B = 10.
q = 2.5
gmin = 2e0
gmax = 1e4
nu = np.logspace(6., 18.)
g = np.logspace(0., 4.1)
n0 = 1.
N = PowerLaw(g, n0, gmin, gmax, q)

jnu = mbs.j_mb(nu, g, N, B)
anu = mbs.a_mb(nu, g, N, B)
Inu = blob.intensity(jnu, anu, 1e16)

ax.plot(nu, jnu)
ax.plot(nu, anu)
ax.plot(nu, Inu)

fig.tight_layout()
fig.show()
```