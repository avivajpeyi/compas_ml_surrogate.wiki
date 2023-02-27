## Exploring the number of training points needed

Tried sampler after training with [10 - 10 000] data points (spaced by 100). The sampler failed (nburn > nsteps, with nsteps=1000). 

| n    | image|
|------|------|
| 100  | ![surr_run_100_corner] |
| 500  | ![surr_run_500_corner] |
| 1000 | ![surr_run_1000_corner] |


In this case, the surrogate has trained with ~500 training points.

## PP Test

Running a PP-test with 100 events (500 training points for each). 
Still running, but atm
1) Sampler fails for several injection sets
2) Sometimes, the sampler finishes and the posterior looks bogus (maybe we need to increase training data/adaptive sampling). 

Examples:

| idx |  detection-matrix | posterior| comments |
|-----|--------------------|----------|---------|
| 628 | ![uni_628]| ![posterior_628]| Looks ok..|
|1071 | ![uni_1071]| ![posterior_1071]|Sampler didn't converge|
|1892 | ![uni_1892]| |Sampler failed (nburn>nsteps)|



[uni_1071]:https://user-images.githubusercontent.com/15642823/221545027-a4a3cdcf-6284-4552-8cc8-94da74be20cc.png
[posterior_1071]: https://user-images.githubusercontent.com/15642823/221545017-b12b90f8-f571-462a-abf6-781c4d3e9824.png
[posterior_628]: https://user-images.githubusercontent.com/15642823/221544732-3bb4f112-d4dd-47d1-a41e-81de206d18b5.png
[uni_628]: https://user-images.githubusercontent.com/15642823/221544748-24d03710-0fb3-4311-a3c0-0a3cfd63a291.png
[uni_1892]: https://user-images.githubusercontent.com/15642823/221545900-b608d09c-8d85-4632-ba9a-2dbde6d7f109.png
[surr_run_1000_corner]: https://user-images.githubusercontent.com/15642823/221540485-e9bc1544-a1f8-4f71-9234-d0b8e7c39c8e.png
[surr_run_500_corner]: https://user-images.githubusercontent.com/15642823/221540477-c38d2bc2-2e22-41cc-ac00-98ddfb3132df.png
[surr_run_100_corner]: https://user-images.githubusercontent.com/15642823/221540450-756eb4b1-02c3-482c-8490-24d37a86ef25.png
