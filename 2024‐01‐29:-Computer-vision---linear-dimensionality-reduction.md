# Motivation

I wanted to explore whether any classic computer vision techniques could help PCA to reduce the dimensionality of Schlieren images in a helpful way. This was mainly just a bit of fun. For each approach, I will show the trajectory of the runs in a 2D subspace computed using PCA on all images.


I will illustrate each filter using the transformed version of this image:

![transformed_images_Original_schlieren_COARSE_sim_39](https://github.com/murraycutforth/schlieren-analysis/assets/11088372/e1886e77-9e66-4bc3-99f7-248ebf91387e)


# Results

## 1. Smoothing + downsampling (10 sigma)

![transformed_images_Smoothed and downsampled - 10 $ sigma$_schlieren_COARSE_sim_39](https://github.com/murraycutforth/schlieren-analysis/assets/11088372/551c2ae9-06a2-42d9-b2d7-4091fed085bd)

![pca_trajectory_Smoothed and downsampled - 10 $ sigma$](https://github.com/murraycutforth/schlieren-analysis/assets/11088372/f9c05494-d9d9-4837-954e-dca9c3c4d7e9)

## 2. Smoothing + downsampling (20 sigma)

![transformed_images_Smoothed and downsampled - 20 $ sigma$_schlieren_COARSE_sim_39](https://github.com/murraycutforth/schlieren-analysis/assets/11088372/b548663b-221e-49d6-ae0a-a5e9387201c9)

![pca_trajectory_Smoothed and downsampled - 20 $ sigma$](https://github.com/murraycutforth/schlieren-analysis/assets/11088372/a2d1915a-dce7-46df-b653-22e0e326b6ba)

## 3. Image quantisation (5 intensity levels)

![transformed_images_Image quantisation - 5 levels_schlieren_COARSE_sim_39](https://github.com/murraycutforth/schlieren-analysis/assets/11088372/2a1225df-991b-4ed1-a49b-332d2c5953ba)

![pca_trajectory_Image quantisation - 5 levels](https://github.com/murraycutforth/schlieren-analysis/assets/11088372/64719b46-6e2a-45d7-8109-d396c7349004)

## 4. Local entropy

![transformed_images_Local entropy_schlieren_COARSE_sim_39](https://github.com/murraycutforth/schlieren-analysis/assets/11088372/ed25eb16-8302-4770-b507-1296004727f8)

![pca_trajectory_Local entropy](https://github.com/murraycutforth/schlieren-analysis/assets/11088372/4f1bfa4c-10c2-44d7-a7f8-83656945b18c)

## 5. Otsu threshold

![transformed_images_Otsu threshold_schlieren_COARSE_sim_39](https://github.com/murraycutforth/schlieren-analysis/assets/11088372/336554c2-f370-47e2-801d-e1b3d4da1afe)

![pca_trajectory_Otsu threshold](https://github.com/murraycutforth/schlieren-analysis/assets/11088372/a7c0ba6e-de61-431c-926e-13518866955a)

## 6. Sobel filter

![transformed_images_Sobel filter_schlieren_COARSE_sim_39](https://github.com/murraycutforth/schlieren-analysis/assets/11088372/f35f6d86-648d-4f4d-a23f-033a1b10d460)

![pca_trajectory_Sobel filter](https://github.com/murraycutforth/schlieren-analysis/assets/11088372/6087e916-0098-42ae-82ff-47dead07842f)

## 7. Butterworth high pass filter

![transformed_images_Butterworth high pass_schlieren_COARSE_sim_39](https://github.com/murraycutforth/schlieren-analysis/assets/11088372/f128e761-a445-4e6b-83b3-3bd1280e1d35)

![pca_trajectory_Butterworth high pass](https://github.com/murraycutforth/schlieren-analysis/assets/11088372/175d31d6-a1ea-4ba4-94e8-99a5d32975c4)


# Conclusions

Fun, but nothing too useful here in my opinion.