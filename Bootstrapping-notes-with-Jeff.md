
Number of DCOs from N Compas runs -- Poisson distributions.  


Currently for bootstrapping
```
for n trials:
    n_dcos[I] = N original + Normal( sqrt(N))  
```

Illya's suggestion:

- We have 1 COMPAS run with 'k' DCOs.
- Draw x from Poisson(mean=k)

```
n_dcos= Poisson(lambda=l).sample(n_trails) 

seeds = [COMPAS.sample(i) for i in n_trials]

```



