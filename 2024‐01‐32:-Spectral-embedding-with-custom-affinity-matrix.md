# Motivation

I wanted to experiment with explicitly accounting for trajectories in the spectral embedding method implemented in the `scikit-learn` library, to optimise for smooth trajectories in the latent space, for sequences of runs.


# Results

Just using the default spectral embedding method, the affinity graph is a RBF kernel (I think):

![se_Euclidean](https://github.com/murraycutforth/schlieren-analysis/assets/11088372/c9c0bda9-d0a9-4d3f-b692-ad7ae3c9a19c)

Enforcing adjacency of all initial frames, as well as adjacent frames within a single trajectory:

![se_First frame adjacency](https://github.com/murraycutforth/schlieren-analysis/assets/11088372/55e75d42-ae43-47d1-9f7e-4a51694556b7)

Enforcing adjacency of equivalent time steps across all runs (weighted by RBF distance):

![se_Time step adjacency](https://github.com/murraycutforth/schlieren-analysis/assets/11088372/7a91e4f6-9c7a-4f36-8fec-7a0121608854)
