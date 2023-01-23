# Important Links

Publication on Journal of Cell Biology: Li et al., 2022; [https://doi.org/10.1083/jcb.202203024](https://doi.org/10.1083/jcb.202203024)

PyPI: https://pypi.org/project/ILEE-CSK/

Github: https://github.com/phylars/ILEE_CSK

Documentation: https://github.com/phylars/ILEE_CSK/wiki
* API https://github.com/phylars/ILEE_CSK/wiki/API#api
* Tutorial https://github.com/phylars/ILEE_CSK/wiki/Tutorial

ILEE-based cytoskeleton image analysis pipeline is now available on Google Colab, a user-friendly interface without requirement on coding knowledge:

* (2D mode)  https://colab.research.google.com/github/phylars/ILEE_CSK/blob/ipynb/ILEE_2D_mode_(V1.0).ipynb
* (3D CPU mode) https://colab.research.google.com/github/phylars/ILEE_CSK/blob/ipynb/ILEE_3D_mode_(V1.0).ipynb
* (3D GPU mode) Google Colab currently not supported (actually, slower than CPU). Please use the library locally for Matlab empowered 3D GPU mode.

<br/>

# ILEE_CSK Introductioin

The eukaryotic cytoskeleton plays essential roles in cell signaling, trafficking, and motion. We aim to provide the best cytoskeleton segmentation-analysis algorithm and platform. 

ILEE_CSK is a Python library that provides a platform for unguided and automated quantitative analysis of cytoskeletal images at high accuracy, which support both 2D and native 3D data structure. ILEE means Implicit Laplacian of Enhanced Edge, which is a local thresholding algorithm that detects and uses the edge of cytoskeleton filaments as the local baseline for fine thresholding. Our robust algorithm captures and computes native pixel/voxel value, first-order derivative (gradient), and second-order derivative (Laplacian) of the image to automatedly generate a threshold image for cytoskeleton segmentation. 
<br/>

![scheme.PNG](https://github.com/phylars/image_host/blob/main/ILEE/scheme.PNG?raw=true)
(Li et al., 2022; https://doi.org/10.1083/jcb.202203024)
<br/>

The binary image of cytoskeleton fraction, together with the raw image is processed to compute more than 10 cytoskeleton indices, which are the matrices that measure the cytoskeletal features, of 5 classes: density, bundling, severing, branching, and directionality. The generated data can be used to determine and discover critical cytoskeletal feature of your own biological samples. 

In general, ILEE_CSK provides following state-of-art features to make outstanding performance:

* Support of native 3D mode, avoiding image projection that losses a considerable amount of information perpendicular to z-axis. 
* Unguided algorithm, avoiding human-bias related to subjective judgment in manual global thresholding, the currently most popular approach.
* High accuracy, the top among the kind. Please read our paper.
* Most complete cytoskeleton index list, with many novel indices developed by ourselves. 
<br/>

# Demo of performance

Below is a demo of the visualized data of selected cytoskeleton indices produced by ILEE. The Demo image is a live sample of Arabidopsis leaf actin, with GFP-fABD2 marker:

![demo1.PNG](https://github.com/phylars/image_host/blob/main/ILEE/demo1.PNG?raw=true)
(Li et al., 2022; https://doi.org/10.1083/jcb.202203024)
<br/>

Below is a comparison of ILEE and other classic image segmentation approaches, by pixel-wise accuracy (top) and indice accuracy (bottom):

![demo2.PNG](https://github.com/phylars/image_host/blob/main/ILEE/demo2.PNG?raw=true)

![demo3.PNG](https://github.com/phylars/image_host/blob/main/ILEE/demo3.PNG?raw=true)
(Li et al., 2022; https://doi.org/10.1083/jcb.202203024)
<br/>

Below is a demo of ILEE performance on other types of eukaryotic cytoskeleton samples. The top is Arabidopsis leaf microtubule; the bottom is human cancer cell actin:

![](https://github.com/phylars/image_host/blob/main/ILEE/demo_other_types.PNG?raw=true)
(Li et al., 2022; https://doi.org/10.1083/jcb.202203024)