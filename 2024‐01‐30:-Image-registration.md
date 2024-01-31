# Motivation

To investigate the feasibility of applying image registration to schlieren images. I had two ideas for this:

1. Register frames within a sequence to each other, showing the deformation between time steps. The determinant of the Jacobian of the deformation field could be used as a rough proxy for expansion (burning or ignition) of the hot kernel, possibly telling us something about the mechanism at work.

2. Register final frames to each other, in order to remove random variations in shock position, which could enhance PCA (because it has no concept of spatial locality in images).

# Methods

I used the nonrigid registration methods from the simpleITK library. In particular, these results are generated using 3rd order b-spline with control points at an interval of 5 pixels. Registration features many other parameters to set, see the code for full details.

Code can be found [here](https://github.com/murraycutforth/schlieren-analysis/tree/main/src/image_analysis)


# Results - intra-sequence registration

Run 39, featuring ignition:

![run_schlieren_COARSE_sim_39_registration_results](https://github.com/murraycutforth/schlieren-analysis/assets/11088372/564cbc50-81e9-47dd-9855-e530a94ebb64)

zoomed image around the kernel:

![run_schlieren_COARSE_sim_39_registration_results_zoomed](https://github.com/murraycutforth/schlieren-analysis/assets/11088372/bc1abd7a-242f-4de2-b54a-7bef39cbd6d7)

And run 26, with no ignition:

![run_schlieren_COARSE_sim_26_registration_results](https://github.com/murraycutforth/schlieren-analysis/assets/11088372/8657de3e-9af5-48aa-a648-65970c6e12e2)

![run_schlieren_COARSE_sim_26_registration_results_zoomed](https://github.com/murraycutforth/schlieren-analysis/assets/11088372/8909e355-72a3-47cc-96a9-aab06a52cf02)


I then looked at some quantitative tracking of the log of absolute value of the determinant of jacobian averaged over a small region around the kernel. If this quantity is positive, the deformation field is increasing volume in that region, if negative then volume is being decreased. I expected to perhaps find positive values for ignition cases, since the kernel is expanding. The reality is more complicated.

![all_det_jac_registration_results](https://github.com/murraycutforth/schlieren-analysis/assets/11088372/34f4dafb-29e0-4d20-b6b0-3f732541671c)


# Results - final frame registration

I also registered the final frame of ignition results together, to see if this approach was capable of improving the clustering of ignition cases, by deforming the images so the same features are present at the same voxels:

![run_Ignition final frames_registration_results](https://github.com/murraycutforth/schlieren-analysis/assets/11088372/94a11650-1951-489d-b32a-e19b760d4463)

The resulting clustering (using a projection computed from PCA on all (un-registered) frames: 

![pca_original_vs_registered](https://github.com/murraycutforth/schlieren-analysis/assets/11088372/cbcfe56d-27a6-483f-a894-b1c26d7e193f)

Possibly a slight improvement but not worth more development.


# Conclusions

I've showed some examples of applying a B-spline non rigid registration to numerical schlieren images. The registration algorithm does struggle with these images, and they don't look very physical after registration. It's possible that investing time in searching the parameter space of registration methods could improve results, but I don't think it's worth it. Just a bit of fun!


