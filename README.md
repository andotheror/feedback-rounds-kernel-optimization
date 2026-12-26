# The Exact Cost of Feedback Rounds in Kernel Optimization

[Paper](main.pdf) | [Paper page](https://andotheror.github.io/p/the-exact-cost-of-feedback-rounds-in-kernel-optimization.html) | [DOI](https://doi.org/10.5281/zenodo.25627450)

How many batches are needed for near-optimal noisy kernel optimization?

The paper characterizes the observation cost of a fixed number of feedback rounds for squared exponential kernels on the cube and sphere and Matérn kernels on the cube. The guarantee concerns the accuracy and confidence of the final recommendation. For known kernel parameters, each additional batch changes the iterated logarithm in the sample complexity. A global fit produces local candidates whose estimation errors can be correlated. When Matérn smoothness is unknown within a fixed compact interval of positive length, two batches attain optimal adaptive expected simple regret, and even fully sequential feedback cannot eliminate the double logarithmic adaptation cost.

Keywords: batched optimization, Matérn kernel, squared exponential kernel, simple regret
