As a first sanity check, I've implemented LD-net for a single schlieren trajectory, where the train and validation sets are alternating snapshots.

## Short (AI generated) summary of the model

The model in the provided code is a type of neural network called a Latent Dynamics Network (LDNet). It consists of two main components: a dynamics network (`nn_dyn`) and a reconstruction network (`nn_rec`). 

The dynamics network is a Multilayer Perceptron (MLP) that takes a latent state and outputs the next latent state. The latent state is initialized as a zero vector and is updated over time using the dynamics network and the forward Euler method for numerical integration.

The reconstruction network is a type of network called a SIREN (Sinusoidal Representation Network). It takes as input the concatenation of the spatial coordinates and the latent state at a given time, and outputs a scalar value.

The forward pass of the model involves integrating the latent dynamics over time and then using the reconstruction network to generate the output for each spatial coordinate at each time step.

This model is trained by minimizing the mean squared error between the model output and the ground truth.

\textbf{Note that I had to modify the original implementation so that the reconstruction network is a SIREN rather than a MLP to obtain good results.}

## Results

Loss function:

![ldnet_losses](https://github.com/murraycutforth/schlieren-analysis/assets/11088372/f988c45d-ae43-4811-8286-96289305b253)

Validation images during training:

![ldnet_val_000](https://github.com/murraycutforth/schlieren-analysis/assets/11088372/fdfd4cdc-3a2e-4493-b56b-8a7f78a7f6c0)
![ldnet_val_010](https://github.com/murraycutforth/schlieren-analysis/assets/11088372/9fd3fc7e-35c4-4b13-b211-5c085d5fa3d6)
![ldnet_val_020](https://github.com/murraycutforth/schlieren-analysis/assets/11088372/bde504da-11cb-49f1-a2f5-751457da1997)
![ldnet_val_030](https://github.com/murraycutforth/schlieren-analysis/assets/11088372/507a8d93-8d35-46c3-b794-5c8f3eb76f5f)
![ldnet_val_040](https://github.com/murraycutforth/schlieren-analysis/assets/11088372/8072daef-3f44-4013-9266-e7c58a629b56)
![ldnet_val_050](https://github.com/murraycutforth/schlieren-analysis/assets/11088372/6cfe1d50-761e-455f-ae78-eec211de9081)

Latent dynamics at end of training:
![ldnet_latents_050](https://github.com/murraycutforth/schlieren-analysis/assets/11088372/78baebdd-2ebf-40d3-9b14-6cc7036b6b19)

## Next steps

In order to go beyond a trivial mapping from latent space to time, we will introduce forcing data to the input of the dynamics net, and reconstruct trajectories from multiple simulations.
