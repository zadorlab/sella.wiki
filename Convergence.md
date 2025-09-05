Sella by default seeks to determine convergence based on the maximum force, `fmax`, and one can also limit the maximum number of steps, `steps`.

```
opt = Sella(atoms, ...)
opt.run(fmax=1e-3, steps=1000)
```

It is also possible, however, to use custom convergence criteria based on the generator of the dynamics object as also explained in [#60](https://github.com/zadorlab/sella/issues/60):

```
opt = Sella(atoms, ...)
for i in opt.irun(fmax=0):
    if custom_convergence_criteria(atoms):
        break
```