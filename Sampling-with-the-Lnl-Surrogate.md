


## Exploring the number of training points needed

Tried sampler after training with [10 - 10 000] data points (spaced by 100). The sampler failed (nburn > nsteps, with nsteps=1000). 

| n    | image|
|------|------|
| 100  | ![surr_run_100_corner] |
| 500  | ![surr_run_500_corner] |
| 1000 | ![surr_run_1000_corner] |



[surr_run_1000_corner]: https://user-images.githubusercontent.com/15642823/221540485-e9bc1544-a1f8-4f71-9234-d0b8e7c39c8e.png
[surr_run_500_corner]: https://user-images.githubusercontent.com/15642823/221540477-c38d2bc2-2e22-41cc-ac00-98ddfb3132df.png
[surr_run_100_corner]: https://user-images.githubusercontent.com/15642823/221540450-756eb4b1-02c3-482c-8490-24d37a86ef25.png


In this case, the surrogate has trained with ~500 training points.

## PP Test

Running a PP-test with 100 events (500 training points for each). 
Still running, but atm
1) Sampler fails for several injection sets
2) Sometimes, the sampler finishes and the posterior looks bogus (maybe we need to increase training data/adaptive sampling). 

![pp_plot_1]
This type of pp-plot means we have over-constrained the posterior


Examples:

| idx |  detection-matrix | posterior| comments |
|-----|--------------------|----------|---------|
| 628 | ![uni_628]| ![posterior_628]| Looks ok..|
|1071 | ![uni_1071]| ![posterior_1071]|Sampler didn't converge|
|1892 | ![uni_1892]| |Sampler failed (nburn>nsteps)|


[uni_1071]:https://user-images.githubusercontent.com/15642823/221545027-a4a3cdcf-6284-4552-8cc8-94da74be20cc.png
[uni_628]: https://user-images.githubusercontent.com/15642823/221544748-24d03710-0fb3-4311-a3c0-0a3cfd63a291.png
[uni_1892]: https://user-images.githubusercontent.com/15642823/221545900-b608d09c-8d85-4632-ba9a-2dbde6d7f109.png
[posterior_1071]: https://user-images.githubusercontent.com/15642823/221545017-b12b90f8-f571-462a-abf6-781c4d3e9824.png
[posterior_628]: https://user-images.githubusercontent.com/15642823/221544732-3bb4f112-d4dd-47d1-a41e-81de206d18b5.png

## Investigating a 'biased' posterior

Simulating the following system:

|Data|Corner|
|-----|------|
|![uni_tru] | ![corner_lnl_true]|

THIS IS THE TRUE EVENT -- True Lnl: -295.35

Now, trying to train with different amounts of data:
![learning_curve]


The validation error is really high!!

Here is a plot of the numerical Lnl vs surrogate Lnl when the surrogate is trained with ~400 datapoints:
![model_diagnostic_err](https://user-images.githubusercontent.com/15642823/227391978-21b8c6ba-c6b9-4561-92ee-0761608dfac2.png)

**QS FOR ILYA**
What is the numerical LnL uncertainty? I should try to account for that in the GP (right now I am assuming our numerical LnL measurements are perfect). Unc in COMPAS? Unc in comsic integrator?



Sampling with different trained models (each using more data):
|Ntrain| Corner| true - pred LnL|
|------|--------|----|
|100| ![n100_corner]| 0|
|250| ![n250_corner]| 0|
|500| ![n500_corner]| 0.19|
|1000| ![n1000_corner]| 0.23|


***

### inf Lnl bug at high muz values! 
Some regions of the parameter space --> lnl ~ -inf

| Uni  | Lnl Training Data  |
|------|---|
| ![uni_inf_lnl]     |  ![cache_inf_lnl] |


[uni_inf_lnl]: https://user-images.githubusercontent.com/15642823/227390997-132ce3d3-ec24-41eb-b3de-1dc6b552e621.png
[cache_inf_lnl]: https://user-images.githubusercontent.com/15642823/227390875-05a644c3-ac2b-4ee5-bae9-097a022ddf45.png



[learning_curve]: https://user-images.githubusercontent.com/15642823/222046956-86237ac7-af06-42a3-9b96-8f6acd980936.png
[uni_tru]: https://user-images.githubusercontent.com/15642823/222046958-28e9b094-49bb-472d-8787-86e464b4be51.png
[corner_lnl_true]: https://user-images.githubusercontent.com/15642823/222046961-d9a835f9-f446-4bce-b03f-4b25bbddccd9.png
[n100_corner]: https://user-images.githubusercontent.com/15642823/222046954-4edd4719-39db-440f-9fa7-7a544a8884c4.png
[n1000_corner]: https://user-images.githubusercontent.com/15642823/222046929-b299a774-81f6-4265-9751-7d6ffea3c089.png
[n500_corner]: https://user-images.githubusercontent.com/15642823/222046943-64248ea1-c726-4977-b09a-123629aade60.png
[n250_corner]: https://user-images.githubusercontent.com/15642823/222046948-604cd760-830f-4ca7-b6cf-eeb3d4f15cc0.png

[pp_plot_1]: https://user-images.githubusercontent.com/15642823/227379476-35d36827-587b-49ab-b988-3b23d90151c4.png



***
## Investigating model with different numbers of training points


![uni_inv](https://user-images.githubusercontent.com/15642823/227399574-3945c7da-564d-46da-8a0f-de830ebcc0e8.png)
![cache_inv](https://user-images.githubusercontent.com/15642823/227399595-27c1ca16-664c-41cb-b6e9-26644161179a.png)



|N     |pic    |
|------|-------|
|100    |![model_100]    |
|500    |![model_500]    |
|1000    |![model_1000]    |
|2000    |![model_2000]    |

[model_100]:https://user-images.githubusercontent.com/15642823/227399718-c7d7a498-4fee-4615-aad7-dc4d96155353.png

[model_500]:https://user-images.githubusercontent.com/15642823/227399707-82d6128f-e9a3-45c3-8ce6-77c8aaf66b31.png

[model_1000]:https://user-images.githubusercontent.com/15642823/227399803-4ae3e6e6-7e2b-4c44-8b0d-eecfef2c755e.png
[model_2000]:https://user-images.githubusercontent.com/15642823/227399675-d25a2201-80d5-4b00-92af-ab959585e5ec.png



![learning_curve](https://user-images.githubusercontent.com/15642823/227402638-77d8aa6a-0faf-44d6-8d4a-7b545b86f400.png)

