# Image Matching Pipeline
The Image Matching Pipeline is the part of the Photogrammetry program, that searches for the relative position of images to each other. This pipeline consists of multiple independent algorithms, each of which can be exchanged or differently parameterized.
Photogrammetry programs such as AliceVision Meshroom can use additional algorithms, which together with the Image Matching Pipeline results in the Photogrammetry Pipeline.
Let's first take a look at the classical Image Matching Pipeline

## Image Matching Pipeline
![Classical Image Matching Pipeline][classical-pipeline]

The Image Matching Pipeline is split into four steps as displayed in the image above Feature Detection, Feature Extraction, Feature Matching and Geometric Transformation Estimation.

The concept behind the pipeline stems from human perception, where edge detection plays a major role, since the eye can detect local differences far better than global ones due to lateral inhibition. As a result, it helps humans in object recognition, where edges and shadows carry significant information about the spatial location of objects.

### Edges and Corners
* An **edge** is defined as a discontinuity or sharp change in intensity.
* A **corner** occurs at the boundary of two edges.

Since the intensity change is almost constant along the whole edge, corners are specifically searched for as keypoints in images. Corners are more likely to be unique in the image region

### Feature Detection
* Feature Detection is the process of searching for unique keypoints in images, such as edges or corners.

### Feature Extraction
* During the Feature Extraction step, a descriptor is computed, that encodes information about the local region, where the feature has been detected.

### Feature Matching
* In the Feature Matching step, similar descriptors are searched between multiple images in order to find matches between them.

### Geometric Transformation Estimation
* Lastly the Geometric Transformation Estimation searches for homographies, that match rotation, translation and scale between the images.

## Scale Invariant Feature Transform (SIFT)
Todays most used algorithm for feature detection and extraction is the Scale Invariant Feature Transform (SIFT), which was initially proposed by David G. Lowe in XX.XX.XXX.
It produces 128-element sized vectors, called descriptors, for every keypoint, that encode information about a keypoints local region and orientation. The following section will give a quick introduction to the methodology behind SIFT in order to reference similarities with the later proposed Deep Feature Matching Algorithm. 

### Requirements for the algorithm
In order for the algorithm to be used effectively in Photogrammetry, the following key-performance-indicators have to be met:
* Scale Independent
* Robust against image noise
* **🔴TODO: All KPIs🔴**

### Description of the SIFT algorithm

#### Generating the Scale Space
![SIFT Pyramid][sift-pyramid]

First a scale space is created as depicted in the image above.
1. The lowest image in the pyramid is the original image
2. The image above is smoothed with the scale parameter $\sigma$
3. This is repeated for a defined number of layers
4. All of the layers together are called octave
5. After an octave is finished, the image is scaled down so that it is only $\frac{1}{4}$ the size of the original image
6. The steps i-v are repeated, so that a pyramid of multiple octaves is created
7. The Difference of Gaussian (DoG) pyramid can now be calculated, by subtracting the neighboring images in an octave (see image X right)

#### Searching for extrema
![SIFT Extrema][sift-extrema]

In the two middle images of an octave, the algorithm searches for extrema, by looking at each pixel and determining if it has the maximum or minimum value of it's neighboring 8 pixels and it's respective 9 neighboring pixels of the upper and lower layer. This step is repeated in every octave.
**🔴The extrema in the upper octaves are given in downscaled pixel-coordinates, they have to be upscaled to the original pixel-coordinates🔴**

#### Filtering the keypoints
First features are filtered, by discarding features with low contrast.
Second features are discarded, if they lay on edges.

#### Caclulating the Orientation
![Histogram, divided in 10 degree bins][sift-histogram]

In a defined region around the feature, the gradient orientations of each pixel are calculated and the results are entered into a histogram with 36 bins 10° bins, that can be seen in the image above. The maximum bin is the main orientation.

#### Calculating the Descriptor
![SIFT Descriptor][sift-descriptor]

A 16-element big grid is laid around the feature point in the direction of the orientation, where each element consists of 16 pixels. For every element in the grid, a histogram of 8 bins is calculated. The bins of all diagrams are stored in a vector of the size $16 \cdot 8 = 128$, that is called the descriptor

**To sum up:** Because of the octaves with different downsampled images and the smoothing with the factor $\sigma$, the features are robust against scaling. Since the descriptor is calculated relative to it's orientation, this means that the features are also robust against rotation and distortion.

## Nearest Neighbor Search
**🔴TODO: Complete Nearest Neighbor Search, might belong to SIFT🔴**

The next step in the image matching pipeline is feature matching, which searches for similar descriptors in different images. Because the descriptors are represented by vectors, the similarity can be calculated with the l2-distance (or euclidian distance) as shown below.
$$l2 = \sqrt{\sum_{i=0}^n{v_i^2}}$$
TODO: check if l2-distance is used here.
For every descriptor in image A, the l2-distance to every descriptor in image B is calculated. Afterwards the distances are sorted from minimum to maximum distance and a ratio test is carried out.
This test calculates the ratio between the best matching descriptors (the ones with minimal l2-distance) and the second best matching descriptors. If the ratio is above a certain threshold, the match is discarded, otherwise the features are matched.

### Geometric Transformation Estimation
**🔴TODO: Geometric Transformation Estimation Section.🔴**

<p align="right"><a href="https://github.com/mirkosprojects/MeshroomDFM/wiki/Deep-Feature-Matching"><strong>Deep Feature Matching »</strong></a></p>

[classical-pipeline]: https://github.com/mirkosprojects/MeshroomDFM/blob/main/images/classical_pipeline.png
[sift-descriptor]: https://github.com/mirkosprojects/MeshroomDFM/blob/main/images/sift_descriptor.png
[sift-pyramid]: https://github.com/mirkosprojects/MeshroomDFM/blob/main/images/sift_gauß_pyramid.png
[sift-histogram]: https://github.com/mirkosprojects/MeshroomDFM/blob/main/images/sift_histogram.png
[sift-extrema]: https://github.com/mirkosprojects/MeshroomDFM/blob/main/images/sift_local_extrema.jpg