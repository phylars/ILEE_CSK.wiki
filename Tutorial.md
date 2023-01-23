# For users without Python experience

First of all, **please consider using our Google Colab pipeline (see homepage, https://phylars.github.io/ILEE_CSK/)**, which totally avoid you from using a Python IDE (Integrated Development Environment). Otherwise, please read the tutorial below:

ILEE_CSK is a Python library, which means you need to set up a Python environment to process your data.

For beginners without any Python experience, we recommend the one-step way: [Anaconda](https://www.anaconda.com/). Please find the Anaconda installer that applies to your system at https://www.anaconda.com/products/individual, and install. The default environment provided by Anaconda also includes most of the libraries you need to process your data.

Anaconda is a well-established Python IDE; Spyder is for scientific calculation and visualization; therefore, you should regard it as a powerful calculator. When you have completed installing the library, open Spyder to compute your samples. You can use either the search engine on Spyder in your apps or open the Anaconda Navigator. An example is provided below:

![spyder.png](https://github.com/phylars/image_host/blob/main/ILEE/spyder.png?raw=true)

Next, you need to install ILEE_CSK and are going to use command lines. **Please note that you should NOT use Windows command lines, but instead, open the Anaconda Prompt and enter your install commands**; this makes the intended libraries installed in the Anaconda environment rather than the windows default Python environment. 

You can either search Anaconda Prompt in your apps or use the Anaconda Navigator to open it. Here is a visual example of how it should look:

![cmd.png](https://github.com/phylars/image_host/blob/main/ILEE/cmd.png?raw=true)

![cmd1.png](https://github.com/phylars/image_host/blob/main/ILEE/cmd1.png?raw=true)

The photo above shows the interface where you can install any library. We use this interface for installing packages; do not use Spyder for installing purposes. 

After you open the Anaconda Prompt, please check the next step to install the ILEE_CSK library.

------

# Installing ILEE_CSK

<br/>

ILEE_CSK is available on PyPI:

```sh
pip install ILEE_CSK
```

ILEE_CSK supports MATLAB-based GPU acceleration for native-3D image processing. If you have a MATLAB license and a CUDA GPU and wish to proceed with the 3D mode, please refer to *Batch processing by 3D mode on the GPU* section on the Tutorial page.

------

<br/>

# (optional) Installing napari for 3D visualization

<br/>

The [napari](https://napari.org/) is a multi-dimensional image viewer for Python. It is an outstanding tool for confocal image visualization, especially for visualizing 3D images. We recommend you directly follow the instructions to install napari on their website at https://napari.org/.

------

<br/>

# Cytoskeleton indices computation

<br/>

## Batch processing all samples in a document

Confocal images of cytoskeletons are usually taken as 3D stacks (Native 3D structure). The program supports batch processing of files starting from raw stack images in format of .TIFF regardless of whether you prefer 2D or 3D mode, which is our recommended way to process your data. If the source images are already 2D, please check the API to process the images individually.

<br/>

### Generating TIFF raw images by FIJI (ImageJ). 

[FIJI](https://fiji.sc/) is a Java-based free-to-use image processing GUI software that is optimized for scientific use. If you do not already have it installed, please install it onto your device. Be sure to put all your confocal image files in the same folder. Then open FIJI and select Process => Batch => Convert.

![fiji_batch.png](https://github.com/phylars/image_host/blob/main/ILEE/fiji_batch.png?raw=true)

The Input folder is the one that contains your raw confocal-format files; the Output is the folder you would like to put in your generated TIFF files. Please note that output format **MUST BE** tiff, interpolation **MUST** be none, and scale factor **MUST BE** 1. This makes sure your tiff is raw data.

<br/>

### Find your channel index and K2

To learn the data structure of the raw TIFF files you previously generated to finish parameter setting, please go to the path of one of the generated TIFF files and read it by skimage.io, such as:        

```python
image_example_path = 'D:/my_experiments/generated_TIFF_images/sample_001.tiff'
from skimage import io
img = io.imread(image_example_path)
```

Generally, the img should be a 4D array, and the dimension with the smallest size amongst the four dimensions should be the fluorescence channel. (For Python novice, you can check the Spyder variable explorer on the column "size"). For example, when using an Olympus confocal system, a user can get an array out of our image with the dimension size of (25, 3, 800, 800), which means (z, channel, x, y). Different confocal systems have numbers that occur in different orders. 

NOTE: Our batch processing pipeline function requires the channel to be the dimension with the smallest size and the dimension with  the second lowest size to be z-axis resolution, which applies to most of the cytoskeleton confocal images. It is because the number of channels is generally no more significant than five, with a maximum of four fluorescence channels plus a transmission channel; the z-stack number is usually greater than five to cover the total cell. If there is an abnormal data structure, the batch processing function may not apply for the current version. We recommend you report your special case to us to help us improve the compatibility for the library. 

In order to figure out which of the channels is the cytoskeleton fluorescence channel, analyze. Generally, the channel order will be the same as the confocal setting and be aware that the Python index starts from 0 instead of 1. For example, when using channel 1 to see GFP-labeled actin, channel 2 to see chloroplast far-red light, and an added transmission channel to see the bright field, the objective index should be 0 (channel 1). However, to verify which one is the objective channel, try visualizing their projected image:

To run batch processing, you need to figure out which of your channel is the cytoskeleton fluorescence channel you want to analyze. Generally, the channel order will be the same as the confocal setting and be aware that the Python array index starts from 0 instead of 1. For example, if your fist channel is GFP-labeled actin, and the second channel is chloroplast far-red light, with an third transmission channel to see the bright field, then the objective index should be 0 (for the first channel). However, we highly recommend you verify the channel index. To do this, you can try visualizing the projected image:

```python
import matplotlib.pyplot as plt
img = img[:,0,:,:] # This is assuming my data structure is (25, 3, 800, 800) and I guess 0 is my actin channel index. You should locate your channel dimension and use the channel indexes you want to check.
img = np.amax(img, axis=0) #In my case, my first dimension (index 0) is z-axis, if your z-axis is another dimension, please change accordingly.
#run this three line together:
plt.figure(figsize = (18, 18))
plt.imshow(img)
plt.show()
```

Another way is to directly see the 3D voxel image by napari:

```python
import napari
with napari.gui_qt():
    viewer = napari.Viewer()
    for i in range(3): #This 3 is the total number of your channels. Change accordingly.
        viewer.add_image(img[:,i,:,:])   
```

<br/>

After figuring out your data structure and the index of your objective channel, you can start to evaluate your K2 for the sample batch using the function **opt_k2**. For example, if my index of cytoskeleton fluorescence channel is 0, you can do like such:

```python
import ILEE_CSK
folder = 'D:/my_experiments/generated_TIFF_images/'
the_optimal_K2 = ILEE_CSK.opt_k2(folder_path = folder, target_channel = 0)
```

It is also possible to only have one channel when taking confocal images, in which case, the input data structure may be a 3D array rather than 4D. In that case, it needs to set target_channel to None.

```python
the_optimal_K2 = ILEE_CSK.opt_k2(folder_path = folder, target_channel = None)
```

<br/>

### Batch processing by 2D mode

After determining the optimal K2 for the sample pool, you can finish batch processing by one step using the same fluorescence channel index:

```python
results = ILEE_CSK.analyze_document_2D (folder_path = folder, obj_channel = 0, k2 = the_optimal_K2)
```

Please read the API to learn about the parameters. The obj_channel should be your targeted channel index, or None if imported Tiffs are 3D array. 

The "results" will be a table in format of Pandas DataFrame, which you can check and process within python IDE. You may also want to directly output it as an Excel file, which can be done as such:

```python
result.to_excel('D:/my_experiments/generated_TIFF_images/analysis_result.xlsx')
```

<br/>

### Batch processing by 3D mode on CPU

Batch processing on 3D mode use a similar pipeline function that is easy to use. We recommend no less than 16G memory, otherwise it may fail. You need to manually check your voxel size on x/y- and z-axis by μm, if you don't remember. A straightforward way is to check by FIJI (ImageJ); after open one of you samples, select Image => Show Info to achieve it. In the example above, my voxel size is 0.132μm on the x/y-axis and 0.5μm on the z-axis. 

![fiji_info.png](https://github.com/phylars/image_host/blob/main/ILEE/fiji_info.png?raw=true)

Then, initiate the batch processing function in 3D mode using the channel index, K2, and voxel size you have obtained. Here is an example using the image information of mine:

```python
results = ILEE_CSK.analyze_document_3D (folder_path = folder,
                                        obj_channel = 0, #example value; should be your cytoskeleton channel
                                        k2 = the_optimal_K2, 
                                        xy_unit = 0.132, #example value
                                        z_unit = 0.5, #example value
                                        pixel_size = 0.132, #example value
                                        single_k = True, 
                                        use_GPU = False)
```

The setting above uses CPU mode, which is very slow (5~7min per 25x800x800 image on i7-6700K). Therefore, we highly recommend turn on single_k mode to save half of the time with an acceptable sacrifice at accuracy on thick filaments.

<br/>

### Batch processing by 3D mode on GPU

If a valid GPU and MATLAB are accessible, we highly recommend using GPU mode to conduct 3D mode computation. Make sure the MATLAB includes the necessary Support Packages: https://www.mathworks.com/help/gpucoder/gs/install-prerequisites.html.

The CUDA Toolkit can be installed at https://developer.nvidia.com/cuda-gpus, if you did not. We did not test if AMD GPU works on MATLAB. You are welcomed to tell us about your AMD GPU. 

Finally, please install the MATLAB Engine module for the python environment: https://www.mathworks.com/help/matlab/matlab_external/install-the-matlab-engine-for-python.html. When using the Anaconda, please make sure to use the Anaconda Prompt rather than the Apple or Windows cmd.

When ILEE_CSK is imported with MATLAB Engine module (matlab.engine) installed, a conformation message will be printed:

![](https://github.com/phylars/image_host/blob/main/ILEE/matlab%20installed.PNG?raw=true)

Otherwise, it will say:

![](https://github.com/phylars/image_host/blob/main/ILEE/matlab%20not%20installed.PNG?raw=true)

However, it is not a system error, and all the other functions will be fine.

If the MATLAB Engine is recognized, then run batch processing on 3D mode with the GPU by setting use_GPU = True:

```python
results = ILEE_CSK.analyze_document_3D (folder_path = folder,
                                        obj_channel = 0, #example value; should be your cytoskeleton channel
                                        k2 = the_optimal_K2, 
                                        xy_unit = 0.132, #example value
                                        z_unit = 0.5, #example value
                                        pixel_size = 0.132, #example value
                                        single_k = True, 
                                        use_GPU = True)
```

This mode additionally requires a temporary directory to save the image and matrix data. The default path is 'D:/MATLAB_temp' and sets automatically. If you do not have a Disk D:/ or wants to change it, change it by:

```python
ILEE_CSK.temp_directory = 'your_preferred_path'
```

<br/>

## Processing single sample

Please refer to our API where we discribe functions for ILEE thresholding and index compuation for single image sample.  

While it can be very flexible, here are examples of how single image files can be processed. This is a 2D mode example:

```python
import ILEE_CSK
from skimage import io
import numpy as np
img = io.imread('your_path') #substitute to your tiff file path
img = ILEE_CSK.rearrange_image_dimension(img, target_channel = 0) #Assuming that my array is 4D (including channel demension and my objective channel is 0)
img = np.amax(img, axis=0) #maximum projection
img = img-img.min() #cut off useless values for LUT
img = img.astype('float') #make it float data type
img_dif = ILEE_CSK.ILEE_2d (img, k2 = 666, k1 = 2.5, pL_type = 'pL_8', gauss_dif = True)
my_data = ILEE_CSK.analyze_actin_2d_standard (img = img, img_dif = img_dif, pixel_size = 1)
```

3D mode is similar but without projection:

```python
import ILEE_CSK
from skimage import io
import numpy as np
img = io.imread('your_path') #substitute to your tiff file path
img = ILEE_CSK.rearrange_image_dimension(img, target_channel = 0) #Assuming that my array is 4D (including channel demension and my objective channel is 0)
img = img-img.min() #cut off useless values for LUT
img = img.astype('float') #make it float data type
img_dif_ori = ILEE_CSK.ILEE_3d(img, xy_unit = 0.053, z_unit = 0.16, k1 = 2.5, k2 = 666, single_k1 = False, use_matlab = True, use_matlabGPU = True, gauss_dif = True) #I assume I have a CUDA graphic card. Set your own voxel size.
my_data = ILEE_CSK.analyze_actin_3d_standard (img = img, img_dif_ori = img_dif_ori, xy_unit = 0.053, z_unit = 0.16)
```

------

<br/>

# Image visualization

## Checking difference image or binary image

"Difference image" means the pre-processed input image minus the threshold image -- literally to see the contrast level between the input cytoskeleton image and the threshold image. Binary image means the segmented cytoskeleton fraction, where 1 (True) means the pixel is judged as cytoskeleton and 0 (False) means not. Below is an example how to visualize it for 2D mode:

```python
import ILEE_CSK
from skimage import io
import numpy as np
import matplotlib.pyplot as plt

img = io.imread('your_path') #substitute to your tiff file path
img = ILEE_CSK.rearrange_image_dimension(img, target_channel = 0) #Assuming that my array is 4D (including channel demension and my objective channel is 0)
img = np.amax(img, axis=0) 
img = img-img.min() 
img = img.astype('float')
img_dif = ILEE_CSK.ILEE_2d (img, k2 = 666, k1 = 2.5, pL_type = 'pL_8', gauss_dif = True)

#check your difference image:
plt.figure(figsize = (16,16))
plt.imshow(img_dif)
plt.axis('off')
plt.show()

#check your binary image:
img_binary = img_dif > 0
plt.figure(figsize = (16,16))
plt.imshow(img_binary)
plt.axis('off')
plt.show()
```

<br/>

Below is an example for 3D mode, napari is used for 3D visualization:

```python
import ILEE_CSK
from skimage import io
import numpy as np

img = io.imread('your_path') #substitute to your tiff file path
img = ILEE_CSK.rearrange_image_dimension(img, target_channel = 0) #Assuming that my array is 4D (including channel demension and my objective channel is 0)
img = img-img.min() 
img = img.astype('float') 
img_dif_ori = ILEE_CSK.ILEE_3d(img, xy_unit = 0.053, z_unit = 0.16, k1 = 2.5, k2 = 666, single_k1 = False, use_matlab = True, use_matlabGPU = True, gauss_dif = True) 

from skimage.transform import resize
import napari
#remember the output of ILEE_CSK.ILEE_3d generally has cuboid rather than cubic voxel, so you must interpolate it into cubic voxels, such as below:
img_interp = resize(img, (30,800,800)) #Assuming I have a 10*800*800 input in the very beginning, so is my img_dif. Given that 0.16/0.053 ~= 3, I will interpolate it into 30*800*800. This image will exactly look like your biological sample. 
img_dif = resize(img_dif, (30,800,800))
img_binary = img_dif > 0

#open a napari viewer and import your o 2D or 3D images. 
with napari.gui_qt():
    viewer = napari.Viewer()
    viewer.add_image(img_binary)
    viewer.add_image(img_interp)
```
