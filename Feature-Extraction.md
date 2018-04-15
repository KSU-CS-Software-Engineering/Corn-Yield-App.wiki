# Features
Attributes called "features" are pulled from an image to be used as values in a machine learning model. These features essentially describe any specific image. The two current features used for this project are listed below:

1. Front facing Kernel Count  - The number of kernels visible in the image.
2. Avg. Width to Height Ratio - The average width to height ratio of all kernels in an image. 

While only two features are listed, they're are presumably more to be found. And with a greater number of features, images can more specifically be described, increasing the accuracy of a machine learning model.

## Extraction process
The process of extracting these features from corn images will be explained below.
### Mask

### Contour
With the ear of corn now isolated from its background, the next step is isolating each individual kernel from one of another. This is done by finding the contours between kernels, which is described as a curve of pixels of 
similar intensity. In the context of this project, the contours will ideally trace the ridges between each kernels as they are darker than the kernels themselves. 

The effectiveness of this method can vary greatly by lighting though. In lighting conditions where shadows are diminished, such as extreme darkness, brightness, or unnatural lighting, these ridges won't be located and a number of kernels will be grouped together instead of being isolated.
### Kernel Counting

