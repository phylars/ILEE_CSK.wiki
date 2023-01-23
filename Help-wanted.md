# Your Help in Need!

Since ILEE_CSK aims to boost the accuracy and efficiency of image analysis of cytoskeleton, which should echo the community's demand, we are excited to learn critical information of related image process algorithms, bugs, and the demand. Please send us an email regarding any issues at lipai@msu.edu, or submit an issue in our GitHub home page (https://github.com/phylars/ILEE_CSK). 

This page will be continuously renewed parallel to our library update.

<br/>

## A General Sparse Linear Solver on GPU

ILEE uses a sparse linear solver, which means GPU acceleration can boost it 10-20 times faster. We have implanted the GPU acceleration mode using MATLAB with CUDA, but it requires users to have a MATLAB license and a CUDA-compatible GPU, which is not general enough. While we searched on the Internet, we could not find any GPU-based sparse linear solver that is general and open-sourced. We hope you can offer any recommendations on how to better substitute for our current solutions. Conditional gradient (CG) algorithm is preferred for the linear solve because it has the best performance in our tests.

<br/>

## Upgrading Skeletonization Algorithm

Many cytoskeleton indices depend on the skeleton image of the binary image (Note: skeleton image is an image rendered by thinning the binary image to one-pixel but remains topological structure.). We are using the Skeletonize function in the scikit-image, which is very slow in 3D mode. It is perhaps because this function uses a single process on CPU (mine is 10-20% CPU usage), and therefore the computational power is not used efficiently. If there are any recommendations on a new function/library for pixel/voxel image skeletonization that uses a faster algorithm or multi-processing mode, please reach out at [lipai@msu.edu](mailto:lipai@msu.edu) or our GitHub page.

<br/>

## Bug report

When following our tutorial/API and find bugs in the code, please report the issue. Please send an image sample and tell us your processing in detail so that we can repeat it.

<br/>

## Tell us your demand

If our algorithm does not fulfill your demands, please let us know what you wish to learn from your cytoskeleton image of your research or what functions you expect to have for our library. We aim to incorporate all possible functions for the community's best interest and therefore need your input to make this possible, so please contact us for anything that can help better our website. Thank you!
