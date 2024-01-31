# Motivation

Wanting to make more use of the temporal aspect of the Schlieren sequences, I assembled the data into a 3rd order tensor, with shape (number of runs, number of features (flattened image), number of time steps), which came out as (26, 66000, 18). I then tried out a couple of different tensor decompositions, using the tensorly library.

# Results

Code: https://github.com/murraycutforth/schlieren-analysis/tree/main/src/tensor_decompositions

In each case, I constructed a rank-2 decomposition. In the case of CPD, the modes can be reconstructed using vector outer products. In the case of Tucker factorisation, the modes can be reconstructed using a k-mode product between the core tensor (2x2x2) and the factors.

![non-negative cp_trajectory_plot](https://github.com/murraycutforth/schlieren-analysis/assets/11088372/5c5a6227-3d8b-4eef-9cc6-2ddf66905811)
![non-negative cp_time_and_run_modes](https://github.com/murraycutforth/schlieren-analysis/assets/11088372/54d5d785-2933-431a-aa29-a14e1c8416cc)
![cp_trajectory_plot](https://github.com/murraycutforth/schlieren-analysis/assets/11088372/8d69d76a-1e2d-493e-88d8-e0ba83341bfa)
![cp_time_and_run_modes](https://github.com/murraycutforth/schlieren-analysis/assets/11088372/47e22994-6d77-4120-8b4c-3ac0b398df06)
![non-negative tucker_trajectory_plot](https://github.com/murraycutforth/schlieren-analysis/assets/11088372/675fd366-91f4-4066-b3eb-bf8bc352cbfd)
![non-negative tucker_time_and_run_modes](https://github.com/murraycutforth/schlieren-analysis/assets/11088372/4b290132-39c1-44a2-8167-4114fde57b58)
![tucker_trajectory_plot](https://github.com/murraycutforth/schlieren-analysis/assets/11088372/c52bc86e-f6a7-433f-bd44-f7a54d00c824)
![tucker_time_and_run_modes](https://github.com/murraycutforth/schlieren-analysis/assets/11088372/cec8e55c-3af5-46c8-af65-b3933433f1e7)
