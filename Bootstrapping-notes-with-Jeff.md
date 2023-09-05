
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
bootstrap_lnl_vals = zeros(n_bootstraps)

for i in n_bootstraps:
   n_dcos= Poisson(lambda=l).sample() 
   compas_seeds = original_compas_population_seeds.sample(n_dcos)
   bootstrap_lnl_vals[i] = likelihood(data, compas_seeds)

unc = std(lnl_vals)
lnl = likelihood(data, original_compas_seeds)
```


---

1. Tests with LnL unc
Ilya predicts uncertainty in LnL ~ uncertainty in N detections. 
Uncertainty in LnL will increase with more detections.

Tests for increasing number of bootstraps
- simulate population
- get LnL + 1000 bootstrap Lnl
- see what the Std(bootstrap lnl) is for different number of bootstraps
- also store the number of detections for all bootstrap events







2. GPU

