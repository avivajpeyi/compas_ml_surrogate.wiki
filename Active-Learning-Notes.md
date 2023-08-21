# Active learning notes

## Papers on Active learning 
### Methods/Algos

1. uncertainty-based sampling: least confident ([Lewis and Catlett](https://www.sciencedirect.com/science/article/pii/B978155860335650026X?via%3Dihub)), max margin and max entropy
1. committee-based algorithms: vote entropy, consensus entropy and max disagreement ([Cohn et al.](http://www.cs.northwestern.edu/~pardo/courses/mmml/papers/active_learning/improving_generalization_with_active_learning_ML94.pdf))
1. multilabel strategies: SVM binary minimum ([Brinker](https://link.springer.com/chapter/10.1007%2F3-540-31314-1_24)), max loss, mean max loss, ([Li et al.](http://dx.doi.org/10.1109/ICIP.2004.1421535)) MinConfidence, MeanConfidence, MinScore, MeanScore ([Esuli and Sebastiani](http://dx.doi.org/10.1007/978-3-642-00958-7_12))
1. expected error reduction: binary and log loss ([Roy and McCallum](http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.588.5666&rep=rep1&type=pdf))
1. Bayesian optimization: probability of improvement, expected improvement and upper confidence bound ([Snoek et al.](https://papers.nips.cc/paper/4522-practical-bayesian-optimization-of-machine-learning-algorithms.pdf))
1. batch active learning: ranked batch-mode sampling ([Cardoso et al.](https://www.sciencedirect.com/science/article/pii/S0020025516313949))
1. information density framework ([McCallum and Nigam](http://www.kamalnigam.com/papers/emactive-icml98.pdf))
1. stream-based sampling ([Atlas et al.](https://papers.nips.cc/paper/261-training-connectionist-networks-with-queries-and-selective-sampling.pdf))
1. active regression with max standard deviance sampling for Gaussian processes or ensemble regressors




### General
- Review paper: https://arxiv.org/abs/2009.00236
- Book on Active learning: https://www.manning.com/books/human-in-the-loop-machine-learning
- "Towards Robust Deep Active Learning for Scientific Computing" https://arxiv.org/abs/2201.12632
- Deep bayesian active learning + image https://arxiv.org/abs/1703.02910
- A Comparative Survey of Deep Active Learning: https://arxiv.org/abs/2203.13450


## Tutorials/worksops

* [Google's Active Learning Playground](https://github.com/google/active-learning): This is a python module for experimenting with different active learning algorithms.
* [deep-active-learning](https://github.com/ej0cl6/deep-active-learning): Python implementations of the following active learning algorithms
* [PyTorch Active Learning](https://github.com/rmunro/pytorch_active_learning): Library for common Active Learning methods
* [active-learning-workshop](https://github.com/Azure/active-learning-workshop):KDD 2018 Hands-on Tutorial: Active learning and transfer learning at scale with R and Python. [PDF](https://github.com/Azure/active-learning-workshop/blob/master/active_learning_workshop.pdf)


## Codebases

- Modal 

Built on scipy+sklearn


- Scikit-activeml
> https://www.preprints.org/manuscript/202103.0194/v1
> https://pypi.org/project/scikit-activeml/

Also built on scipy+sklearn

- Baal

A " Bayesian active learning library" 
Built on pytorch 
Seems like focus on images
https://baal.readthedocs.io/en/latest/notebooks/compatibility/sklearn_tutorial/
https://baal.readthedocs.io/en/latest/
https://arxiv.org/abs/2006.09916


- DeepAL
> https://github.com/ej0cl6/deep-active-learning

-adaptive
> Adaptive sampling technique for 'learning' functional representation of the data
> https://adaptive.readthedocs.io/en/latest/index.html
![](https://adaptive.readthedocs.io/en/latest/_static/logo_docs.webm)
> https://github.com/python-adaptive/adaptive/tree/v1.0.0

- AliPy
Agnostic of pytorch/sklearn/tflow 

https://github.com/NUAA-AL/alipy


