# Sella documentation

Sella is a utility primarily intended for refining approximate saddle point geometries.
It relies on ASE to communicate with electronic structure theory packages such as [NWChem](https://github.com/nwchemgit/nwchem) or [Quantum Espresso](https://github.com/QEF/q-e).

Before learning how to use Sella, you should familiarize yourself with [ASE](https://wiki.fysik.dtu.dk/ase/).
We suggest you follow the [ASE tutorial](https://wiki.fysik.dtu.dk/ase/tutorials/tutorials.html).

## Installing Sella

The best way to install Sella is with the command `pip install sella`. (TODO: this doesn't work yet!)

Sella can also be installed by checking out this repository and running the command `python setup.py install --user`.
This requires Python 3.5+, NumPy, and Cython.
Sella also requires SciPy and ASE, which will be installed automatically if they aren't already available.

## Running Sella

Sella does not provide a shell utility or a graphical interface.
It must be invoked using Python scripts.
Here is an example script:

```python
from ase.build import fcc111, add_adsorbate
from ase.calculators.emt import EMT

from sella import Sella

# Set up your system as an ASE atoms object
slab = fcc111('Cu', (5, 5, 6), vacuum=7.5)
add_adsorbate(slab, 'Cu', 2.0, 'bridge')

# Define any constraints. Here we fix all atoms in the bottom half
# of the slab.
fix = [atom.index for atom in slab if atom.position[2] < slab.cell[2, 2] / 2.]

# Set up your calculator
slab.calc = EMT()

# Set up a Sella Dynamics object
dyn = Sella(slab,
            constraints=dict(fix=fix),
            trajectory='test_emt.traj')

dyn.run(1e-3, 1000)
```

Sella provides an interface that is compatible with the [ASE Optimizer class](https://wiki.fysik.dtu.dk/ase/ase/optimize.html) interface.

***

For an overview of the hyperparameters available in Sella, see the [hyperparameters](https://github.com/zadorlab/sella/wiki/Hyperparameters) page.

To learn how to perform constrained saddle point refinement, see the [constraints](https://github.com/zadorlab/sella/wiki/Constraints) page.