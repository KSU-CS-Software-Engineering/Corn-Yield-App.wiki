# Features
Attributes called "features" are pulled from an image to be used as values in a machine learning model. These features essentially describe any specific image. The two current features used for this project are listed below:

1. Front facing Kernel Count  - The number of kernels visible in the image.
2. Avg. Width to Height Ratio - The average width to height ratio of all kernels in an image. 

While only two features are listed, they're are presumably more to be found. And with a greater number of features, images can more specifically be described, increasing the accuracy of a machine learning model.

## Extraction process
The process of extracting these features from corn images will be explained below.
### Mask
Masking an image is the process of filtering an image to exclude pixels that do not have a desired quality.

Our approach was to extract the corn ear from its background in the image. Since healthy kernels are generally some shade/tint of yellow, we focused on extracting the color yellow from the image. To accomplish this, we used openCV to mask the image and as such exclude pixels that were not yellow. You can find out more about color detection [here](https://www.pyimagesearch.com/2014/08/04/opencv-python-color-detection/). Since yellow is not just one value, we exclude a range of values to get the full range of yellow. RGB is not suitable for this kind of operation and so we used the HSV (Hue, Saturation, Value) representation of colors because it is easier to manipulate for our purposes. After extracting yellow from the image, we had some yellow artifacts that would later affect our contouring in the section below. To remove them, we employed what are known as morphological transformations (erosion and dilation) in openCV. You can find the documnetation [here](https://docs.opencv.org/2.4/doc/tutorials/imgproc/erosion_dilatation/erosion_dilatation.html).         

Note: Erosion and Dilation can also be used to sharpen the boundaries between kernels. Right now it is static in that we apply erosion the same way regardless of the image. Finding a way to adapt levels of erosion or dilation based on the image(as well as parts of the image that need more erosion than others) will help to provide a cleaner base image for the contouring process and thus improving count accuracy.

### Contouring
With the ear of corn now isolated from its background, the next step is isolating each individual kernel from one of another. This is done by finding the contours between kernels, which is described as a curve of pixels of 
similar intensity (intensity from 0 - 255 as contours are found from gray scale images), and drawing them on the corn image. In the context of this project, the contours will ideally trace the ridges between each kernels as they are darker than the kernels themselves. The [OpenCV documentation](https://docs.opencv.org/trunk/d4/d73/tutorial_py_contours_begin.html) briefly goes over the implementation details along with how contours are stored.

The effectiveness of this method can vary greatly by lighting though. In lighting conditions where shadows are diminished, such as extreme darkness, brightness, or unnatural lighting, these ridges won't be located and a number of kernels will be grouped together instead of being isolated. This is a portion of the project which should definitely be improved.

[[https://github.com/KSU-CS-Software-Engineering/Corn-Yield-App/blob/master/wiki_images/contoured_26_batch6.jpg]]

Also, the average width/height of kernels are found in this process where each contour found is treated as a kernel.

### Kernel Counting
There are currently two counting methods that can be called on a contoured image to return a front facing kernel count: the otsu method and the watershed method.

The otsu method attempts to find finer contours using the contoured image from the previous step as a guideline with otsu thresholding. 

[[https://github.com/KSU-CS-Software-Engineering/Corn-Yield-App/blob/master/wiki_images/otsu_26_batch6.jpg]]

The [watershed method](https://en.wikipedia.org/wiki/Watershed_(image_processing)) involves creating a heightmap of a grayscale image then counting the number of enclosed sections. 

[[https://github.com/KSU-CS-Software-Engineering/Corn-Yield-App/blob/master/wiki_images/watershed_26_batch6.jpg]]

As of now the otsu method is used as the default kernel counting algorithm though neither is perfect. The otsu method usually undercounts the number of kernels while the watershed method consistently overcounts the number of kernels. 





