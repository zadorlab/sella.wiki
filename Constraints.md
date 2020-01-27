# Constraints overview

Sella currently supports four types of constraints:
1. Fixing an atom in some or all dimensions
2. Fixing the distance between two atoms
3. Fixing the bending angle defined by three atoms
4. Fixing the dihedral angle defined by four atoms

If compatible ASE Constraint objects are found attached to the `Atoms` object passed to `Sella`, Sella will attempt to convert those constraints into its native format, but this process has not been thoroughly tested. Consider removing all Constraint objects and instead pass those constraints to `Sella` directly.

## Specifying constraints

These constraints can be passed to the `Sella` object:
```python
from sella import Sella
...
dyn = Sella(myatoms,
            constraints=dict(cart=[...],
                             bonds=[...],
                             angles=[...],
                             dihedrals=[...]))
```

### Fixing atoms

The `cart` entry specifies which atoms are to be fixed in space, and optionally in what directions they are to be fixed. If no direction is specified, the atom will be fixed in all three directions.

`cart = [0, 1, 2, (3, 0), (3, 1)]` will fix atoms 0, 1, and 2 in space, while atom 3 will be fixed in both the X and Y directions, but will be free to move in the Z direction.

Note: These are Cartesian directions, not crystal axes.

### Bonds

The `bonds` entry specifies which pairs of atoms are to be kept at a fixed distance. Optionally, it is possible to specify the target distance between a given pair of atoms.

`bonds = [(0, 1), (0, 2), ((1, 3), 1.5)]` will fix the distance between atoms 0 and 1 and between atoms 0 and 2 to their current distance. It will also fix the distance between atoms 1 and 3 to 1.5 Angstrom, regardless of the current distance.

### Angles

The `angles` entry specifies which bending angle defined by three atom indices are to be kept fixed. Optionally, it is possible to specify a target angle (in radians) for a given bend.

`angles = [(0, 1, 2), (0, 1, 3), ((1, 3, 4), pi/4)]` will fix the 0-1-2 and 0-1-3 bending angles to their current value and the 1-3-4 bending angle to 90 degrees.

### Dihedrals

The `dihedrals` entry specifies which dihedral angles defined by four atom indices are to be kept fixed. Optionally, it is possible to specify a target angle (in radians) for a given dihedral.

`dihedrals = [(0, 1, 2, 3), (0, 1, 2, 4), ((1, 2, 3, 5), pi/2)]` will fix the 0-1-2-3 and 0-1-2-4 dihedral angles to their current value and the 1-2-3-5 bending angle to 180 degrees.

## Translations and Rotations

Additionally, Sella will remove translational and rotational degrees of freedom by default whenever possible.
Each translational degree of freedom is removed unless an atom is fixed in the corresponding direction.
If the system is aperiodic and has one or fewer fixed atom, all rotational degrees of freedom will be removed.
If the system has two fixed atoms or is periodic in exactly one dimension, two rotational degrees of freedom will be removed.
In all other cases, no rotational degrees of freedom will be removed.