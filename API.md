# API

------

## General batch-processing pipeline

<br/>

**opt_k2 (folder_path, target_channel = None):**

This functions calculates the optimal K2 for a batch of samples (raw TIFF files) to be analyzed. Please include all samples of different categorical groups to be compared into the same folder.

Parameters:

folder_path : string, a local path of your image samples. The final document name should contain an "/" in the end, for example, folder_path = 'D:/experiment/all my samples/'

target_channel : int, optional. <u>It should be an provided int for most of the situations.</u> If your raw TIFF file does not have the channel dimension, please use default None.

Returns:

K2: float, the estimated optimal K2 for the total batch of sample for comparison

<br/>
<br/>

**analyze_document_2D (folder_path, obj_channel, k2, k1 = 2.5, pixel_size = 1, exclude_true_blank = False, include_nonstandarized_index = False):**

Process and analyze all the raw tiff samples in a folder by 2D mode and output the result as a table (Pandas DataFrame). All images are linearly transformed to 12-bit to be compatible. 

Parameters:

folder_path : string, a local path of your image samples. The final document name should contain an "/" in the end, for example, folder_path = 'D:/experiment/all my samples/'

obj_channel : int. The channel index of cytoskeleton fluoresence in the 4D array read from raw TIFF

k2 : number. The universal K2. Recommend use the optimal K2 calculated by the function opt_k2

k1 = number, optional (default 2.5). The universal K1. Recommended and default is 2.5.

pixel_size : number, optional (default 1). The physical lenghth unit of your pixel, by micrometer (μm). The default is 1. If you set it into the real pixel size, the unit "PU" in the output table should be regarded as μm.

exclude_true_blank: bool, optional (default False). Whether large blank area will be excluded as "true void". This should only be True if you are using photos of single cells (e.g., single layer animal cell) whose background has nothing, rather than tissues. The performance of this parameter is not tested over massive single cell samples. 

include_nonstandarized_index: bool, optional (default False). Whether including output of non-standarized indices which may not be directly used for biological comparison. 

Returns:

Pandas DataFrame, all cytoskeleton indices. It can be processed inside python IDE or export it as excel file. 

<br/>
<br/>

**analyze_document_3D (folder_path, obj_channel, k1, k2, xy_unit, z_unit, pixel_size = 1, single_k1 = True, oversampling_for_bundle = False, use_GPU = False, g_thres_model = 'multilinear', include_nonstandarized_index = False):**

Process and analyze all the raw tiff samples in the folder by 3D mode and output the result as a table (dataframe). All images are automatically transformed to 12-bit to be compatible. Please note that it can be slow if the MATLAB-based GPU acceleration is not available. In 3D mode, K1 = 10^((log10(2.5)+log10(K2))/2).

Parameters

folder_path : string, a local path of your image samples. The final document name should contain an "/" in the end, for example, folder_path = 'D:/experiment/all my samples/'

obj_channel : int, your channel index of cytoskeleton fluoresence in the 4D array read from raw TIFF.
k1 : number The universal K1 you set. Recommend use optimal_K1 = 10**((np.log10(2.5) + np.log10(optimal_K2))/2)
k2 : number The universal K2 you set. Recommend use the optimal K2 calculated by the function opt_k2

xy_unit : number, the unit size of x- and y-axis by μm. Please check using ImageJ.

z_unit : number, the unit size of z-axis by μm, which is also the step size of stack imaging. Please check using ImageJ.

pixel_size : number, optional. The physical lenghth unit (on x- and y-axis) of your voxel, by micrometer (μm). The default is 1. If you set it into the real pixel size, it should be equal to the parameter xy_unit, and the unit "PU" in your output table should be considered as μm.

single_k1 : bool, optional. Whether to use single-K mode (use only K1, see above) to save time. The default is True.

oversampling_for_bundle : Bool, optional (default Flase). Whether oversampling when calculating some bundling features. It has VERY high memory consumption. 

use_GPU : bool, optional. Whether to activate GPU acceleration. We highly recommend you turn it on if you have MATLAB and compatible GPU. The default is False.

g_thres_model: string, choice of either 'multilinear' or 'interaction', default 'multilinear'. The model to estimate gradient threshold in 3D mode. Please check our paper [https://doi.org/10.1083/jcb.202203024](https://doi.org/10.1083/jcb.202203024) Fig. S9. 

include_nonstandarized_index: bool, optional (default False). Whether including output of non-standarized indices which may not be directly used for biological comparison. 

Returns

Pandas DataFrame, all cytoskeleton indices. You can process it inside python IDE or export it as excel file.

<br/>
<br/>

------

## Processing individual sample

<br/>

**rearrange_image_dimension (img, target_channel = None):**

Transform your image array of any dimension order (most likely x(height)-y(width)-z(stack)-channel or channel-x-y-z structure, depending on your confocal microscope) into z-x-y array of your object channel only. This function depends on sorting, so your channel number must be lower than your stack number, and your stack number (z-resolution) must be lower than your x and y resolution.

Parameters

img : 3D or 4D array, the image read from a tiff file by skimage.io

target_channel : int, the cytoskeleton fluorescence channel index. If img is 3D array (only one channel, which is your cytoskeleton), target_channel must be None.

Returns

3D array, the image of your object channel extracted from TIFF-generated 4D array, <u>in z-x-y format</u>. 

<br/>
<br/>

**ILEE_2d (img, k2, k1 = 2.5, pL_type = 'pL_8', gauss_dif = True):**

Generate a difference image (raw_image - threshold_image) as ILEE output for downstream analysis or visualization, using 2D mode.

Parameters

img : float 2D array. An image of z-axis maximum projection of your target channel or the 2D "raw" image. Values should be transformed into float type with 0-4095 dynamic range. For example, if you have a 12 bit int-type image, as img input, then it should be used as img.astype('float'); if you have a 16 bit int-type image, then you should transform img into img = img.astype('float')/65535*4095.

k2 : a number; should be the pre-determined optimal K2 for comparison purpose. 

k1 : The default is 2.5, which can identify one-pixel-size filament.

pL_type : string, Laplacian matrix type. The default and recommended is 'pL_8'. An alternative is 'pL_4'. Please read our publication for further information. 

gauss_dif : Bool, default is True; whether the difference image is slightly gaussian-blurred for smoother render.

Returns

float 2D array, the rendered 2D difference image. 

<br/>
<br/>

**analyze_actin_2d_standard (img, img_dif, pixel_size = 1, exclude_true_blank = False):**

Compute all cytoskeleton indices using 2d raw and difference image as input.

Parameters

img : float 2D array. The input 2D image. 

img_dif : float 2D array. The difference image (raw_image - threshold_image) generated by ILEE_2d.

pixel_size : number, optional. The physical lenghth unit of your pixel, by micrometer (μm). The default is 1. If it is set as the physical pixel size by μm, the unit "PU" in your output table should be regarded as μm as well.

exclude_true_blank : bool, optional (default False). Whether to activate "exclude_true_blank" mode. This means we will detect regions that are purely blank: no non-fluoresence tissue, just pure blank, and cut off these region when calculating area. This may be necessary when you are processing animal cell sample whose image field is not fully covered by the cell. 

Returns

List of 2 DataFrame, all cytoskeleton indices of input sample: [0] general indices, [1] non-biologically-interpretable indices (for developmental purpose). 

<br/>

**ILEE_3d (img, xy_unit, z_unit, k1, k2, single_k1 = False, use_matlab = False, use_matlabGPU = False, gauss_dif = True, g_thres_model = 'multilinear'):**

Generate a difference image (raw_image - threshold_image) as ILEE output for downstream analysis or visualization, using 3D mode.

Parameters

img : 3D array. The input 3D image. Values should be transformed into float type with 12-bit (0-4095) dynamic range. For example, if you have a 12 bit int-type image, as the img input, then it should be used as img.astype('float'); if you have a 16 bit int-type image, then you should transform img into img = img.astype('float')/65535*4095. 

xy_unit : number. The unit size of voxel on x- and y-axis by μm. Please check using ImageJ.

z_unit : number. The unit size of voxel on z-axis by μm, which is also your step size of stack imaging. Please check using ImageJ.

k1 : number. ILEE K1. for 3D mode we recommend K1 = 10^((log10(2.5)+log10(K2))/2).

k2 : number. ILEE K2.

single_k1 : bool, optional. Whether to use single-K mode (use only K1) to save time. The default is False.

use_matlab : bool, optional. Whether to use MATLAB for ILEE. The default is False. 

use_matlabGPU : bool, optional. Whether to activate GPU_acceleration in MATLAB. The default is False. If use_matlab is False, this makes no difference. 

gauss_dif : Bool, optional. Whether the difference image is gaussian-blurred slightly for smoother render. Default is True. 

g_thres_model: string, choice of either 'multilinear' or 'interaction', default 'multilinear'. The model to estimate gradient threshold in 3D mode. Please check our paper [https://doi.org/10.1083/jcb.202203024](https://doi.org/10.1083/jcb.202203024) Fig. S9. 

Returns

float 3D array, the rendered 3D difference image, the same shape as input.  

<br/>

**analyze_actin_3d_standard (img, img_dif_ori, xy_unit, z_unit, oversampling_for_bundle = True, pixel_size = 1):**

Compute all cytoskeleton indices using 3d raw and difference image as input.

Parameters

img : 3D array. Input 3D image

img_dif_ori : 3D array. The difference image to define the cytoskeleton components.

xy_unit : number. The unit size of voxel on x- and y-axis by μm. Please check using ImageJ.

z_unit : number. The unit size of voxel on z-axis by μm, which is also your step size of stack imaging. Please check using ImageJ.

oversampling_for_bundle : bool, optional. Whether to use oversampled image to calculated diameter indices. Recommend to turn on for accuracy. The default is True.

pixel_size : number, optional. The physical lenghth unit (on x- and y-axis) of your voxel, by micrometer (μm). The default is 1. If it is set as using physical length unit such as μm, it should be equal to the parameter xy_unit, and the unit "PU" in the output table should be considered as μm as well.

Returns

List of 2 DataFrame, all cytoskeleton indices of input sample: [0] general indices, [1] non-biologically-interpretable indices (for developmental purpose). 
<br/>

## Image and data visualization and statistics 

**visualize_2D_segment_of_tif (file_path, obj_channel, k2, k1 = 2.5, show_oversampled = True, curving_raw = 0.5):**
Show how ILEE segments a tif image in 2D mode for a single sample.

Parameters
folder_path : string. A local path of your image samples. The final document name should contain an "/" in the end, for example, folder_path = 'D:/experiment/all my samples/'

obj_channel : int. 
Your channel index of cytoskeleton fluoresence in the 4D array read from raw TIFF

k2 : number
The universal K2 you set. Recommend use the optimal K2 calculated by the function opt_k2

k1 : number
The universal K1 you set. Default is 2.5

show_oversampled: bool
Whether show oversampled image (as those used for calculation). Default True.

curving_raw: positive number, default 0.5
For better visualization, convert raw to 0-1 float and powered by this value. If set to 1, show literal raw image, which can be very faint

Returns

Directly show image by plt.
<br/>

**visualize_results (df_result)**:
Using barplot plus single data point to demonstrate your results. Note: your image file name **MUST** be in the format of "XXX-n.tif" where "XXX" is your group name and n is your repeat number. For example, if you have A-1, A-2, A-3, B-1, B-2, and B-3, the your result will have two bars grouping as A and B. 

Parameters:

df_result: dataframe, your result generate by ILEE library. Note: your image file name **MUST** be in the format of "XXX-n.tif".

Return:

Directly show image by plt. 
<br/>

**total_df_multiple_comparison (df, cat_var_column, p_thres = 0.05, column_types = ['float'], p_adjust = 'holm')**:
Conduct multipal comparison (post-hoc test) for significant difference among all groups using adjusted t-test. See https://scikit-posthocs.readthedocs.io/en/latest/generated/scikit_posthocs.posthoc_ttest/?highlight=t-test. The result is shown in alphabetic style (e.g., 'a' is significant from 'b' but not 'ab').

Parameters:
df: dataframe. Each row is a sample and each column is a variable, including grouping variable. 

cat_var_column: string. Your grouping column.

p_thres: float. The threshold of p-value to define signficance. Default 0.05.

column_types: list of strings. All types of column to be compared. Default is  ['float'] only.

p_adjust: strings. Method to conduct post-hoc adjustment for a t-test based multiple comparison. Default is 'holm' for "Bonferroni" method.  Please refer to  scikit-posthocs library https://scikit-posthocs.readthedocs.io/en/latest/generated/scikit_posthocs.posthoc_ttest/?highlight=t-test._tdt, Diameter_sdt, sev_act, branching_act, anisotropy.
