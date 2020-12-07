# Constraints overview

Sella currently supports five types of constraints:
1. Fixing the barycenter of one or more atoms in one or more directions (translation)
2. Fixing the distance between two atoms (bond)
3. Fixing the bending angle defined by three atoms (angle)
4. Fixing the dihedral angle defined by four atoms (dihedral)
5. Fixing net rotation of two or more atoms (rotation)

If compatible ASE Constraint objects are found attached to the `Atoms` object passed to `Sella`, Sella will attempt to convert those constraints into its native format, but this process has not been thoroughly tested. Consider removing all Constraint objects and instead pass those constraints to `Sella` directly.

## Specifying constraints

These constraints can be passed to the `Sella` object:
```python
from sella import Sella, Constraints
...
cons = Constraints(myatoms)
cons.fix_translation(...)
cons.fix_bond(...)
cons.fix_angle(...)
cons.fix_dihedral(...)
cons.fix_rotation(...)
dyn = Sella(myatoms, constraints=cons)
```

If you are using internal coordinates and wish to manually specify some internal coordinates ([[see page on Internal Coordinates|Internal Coordinates]]), then the `Constraints` object must be passed to the `Internals` object constructor. In this case, it is not necessary to pass the `Constraints` object to `Sella`.

```python
from sella import Sella, Constraints, Internals

cons = Constraints(myatoms)
cons.fix_...
internals = Internals(myatoms, cons=cons)
internals.add_...
dyn = Sella(myatoms, internal=internals)
```

### Translation constraints

The `fix_translation` method can be used to fix the barycenter of one or more atoms in one or more Cartesian directions. This can be used to fix individual atoms in place by passing only a single atom index.

Examples:

```python
# Fix atom 0 in the x, y, and z directions
cons.fix_translation(0)

# Fix atom 1 in only the x direction (note: 0, 1, and 2 correspond with x, y, and z respectively)
cons.fix_translation(1, dim=0)

# Fix barycenter of atoms 2, 3, and 4 in all three directions
cons.fix_translation((2, 3, 4))

# Fix net translation of the whole system in all three directions
cons.fix_translation()
```

### Bond constraints

The `fix_bond` method is used to constrain the distance between two atoms to a fixed distance.

Examples:

```python
# Fixes the in-cell distance between atoms 0 and 1 to the current distance.
cons.fix_bond((0, 1))

# Fixes the in-cell distance between atoms 1 and 2 to 1.5 Angstrom.
# NOTE: This doesn't immediately change the geometry!
cons.fix_bond((1, 2), target=1.5)

# Fixes the minimum image convention distance between atoms 2 and 3 to the current distance.
cons.fix_bond((2, 3), mic=True)

# Fixes the distance between atoms 3 and 4 through the (2, 0, -1) periodic cell direction to the current distance.
# NOTE: the mic and ncvecs keyword arguments are incompatible, and cannot be used simultaneously.
cons.fix_bond((3, 4), ncvecs=((2, 0, -1),))
```

### Angle constraints

The `fix_angle` method is used to constrain the bending angle formed by three atoms to a specific value.

Examples:

```python
# Fix the in-cell 0-1-2 bending angle to its current value
cons.fix_angle((0, 1, 2))

# Fix the in-cell 1-2-3 bending angle to 120 degrees
# NOTE: This doesn't immediately change the geometry!
cons.fix_angle((1, 2, 3), target=120)

# Fix the minimum-image convention 2-3-4 bending angle to its current value
cons.fix_angle((2, 3, 4), mic=True)

# Fix the 3-4-5 bending angle to its current value,
# where the 3-4 bond is in the (2, 0, -1) cell direction,
# and the 4-5 bond is in the (0, 1, -1) cell direction
# NOTE: the mic and ncvecs keyword arguments are incompatible, and cannot be used simultaneously.
cons.fix_angle((3, 4, 5), ncvecs=((2, 0, -1), (0, 1, -1)))
```

### Dihedral constraints

The `fix_dihedral` method is used to constrain the dihedral formed by four atoms to a specific value.

Examples:

```python
# Fix the in-cell 0-1-2-3 dihedral angle to its current value
cons.fix_dihedral((0, 1, 2, 3))

# Fix the in-cell 1-2-3-4 dihedral to 180 degrees
# NOTE: This doesn't immediately change the geometry!
cons.fix_dihedral((1, 2, 3, 4), target=180)

# Fix the minimum-image convention 2-3-4-5 dihedral to its current value
cons.fix_dihedral((2, 3, 4, 5), mic=True)

# Fix the 3-4-5-6 dihedral angle to its current value,
# where the 3-4 bond is in the (2, 0, -1) cell direction,
# the 4-5 bond is in the (0, 1, -1) cell direction,
# and the 5-6 bond is in the (-1, 0, 2) cell direction
# NOTE: the mic and ncvecs keyword arguments are incompatible, and cannot be used simultaneously.
cons.fix_dihedral((3, 4, 5, 6), ncvecs=((2, 0, -1), (0, 1, -1), (-1, 0, 2)))
```

### Rotational constraints

The `fix_rotation` method is used to constrain the rotation of a cluster of atoms in one or more directions.

NOTE: While it is technically possible to constrain rotation in just one or two directions, it is currently difficult to control which rotational directions are actually being constrained. Users are advised only to use `fix_rotation` if they wish to remove all rotational degrees of freedom from a cluster of atoms.

NOTE: `fix_rotation` does not currently support periodic boundary conditions. It is currently only possible to constrain rotation of a cluster of atoms in the same periodic cell.

Examples:

```python
# Fix net rotation of atoms 0 and 1
cons.fix_rotation((0, 1))

# Fix net rotation of atoms 0, 1, and 2
cons.fix_rotation((0, 1, 2))

# Fix net rotation of the whole system
cons.fix_rotation()
```
