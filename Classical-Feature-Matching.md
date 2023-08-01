# Image Matching Pipeline
The Image Matching Pipeline is the part of the Photogrammetry program, that searches for the relative position of images to each other. This pipeline consists of multiple independent algorithms, each of which can be exchanged or differently parameterized.
Photogrammetry programs such as AliceVision Meshroom can use additional algorithms, which together with the Image Matching Pipeline results in the Photogrammetry Pipeline.
Let's first take a look at an example for a classical Image Matching Pipeline.

![Classical Image Matching Pipeline][classical-pipeline]  
Image: [Schürlein, Mirko][cite-mirko]

The Image Matching Pipeline above is split into the four steps `Feature Detection`, `Feature Extraction`, `Feature Matching` and `Geometric Transformation Estimation`.

### Feature Detection
* Feature Detection is the process of searching for unique keypoints in images, such as edges or corners. They are marked in the leftmost image above with green circles.

The concept behind feature detection stems from human perception, where edge detection plays a major role, since the eye can detect local differences far better than global ones due to lateral inhibition. As a result, it helps humans in object recognition, where edges and shadows carry significant information about the spatial location of objects.

* An **edge** is defined as a discontinuity or sharp change in intensity.
* A **corner** occurs at the boundary of two edges.

Since the intensity change is almost constant along the whole edge, corners are specifically searched for as keypoints in images. Corners are more likely to be unique in the image region.

### Feature Extraction
* During the Feature Extraction step, a descriptor is computed, that encodes information about the local region, where the feature has been detected. This is necessary in order to track the position of the keypoints through multiple images. The second image above shows a representation of a descriptor that is calculated using the Scale Invariant Feature Transform (SIFT) algorithm, which will be covered later in this wiki.

### Feature Matching
* In the Feature Matching step, similar descriptors are searched for between multiple images in order to find matches between the corresponding keypoints. Matching keypoints are connected with a green line in the third image above.

### Geometric Transformation Estimation
* Lastly the Geometric Transformation Estimation searches for geometric transformations, that match rotation, translation and scale between the images. This step is necessary in order to determine the spatial location of the cameras, that were used to capture the images, which in turn is required for the construction of 3D-scans.

# Evaluating the Image Matching Pipeline by Examples
The next section will describe the Image Matching Pipeline from above by example of the currently most popular algorithms `SIFT`, `Nearest Neighbor Search` and `RANSAC`.

## Scale Invariant Feature Transform (SIFT)
Todays most used algorithm for feature detection and extraction is the Scale Invariant Feature Transform (SIFT), which was initially proposed by David G. Lowe in 1999.
It produces 128-element sized vectors, called descriptors, for every keypoint, that encode information about a keypoints local region and orientation. The following section will give a quick introduction to the methodology behind SIFT in order to reference similarities with the later proposed Deep Feature Matching Algorithm. 

### Difference of Gaussian (DoG) Pyramid
![SIFT Pyramid][sift-pyramid]  
Image: [Lowe, D.G. Distinctive Image Features from Scale-Invariant Keypoints][cite-sift-url]

First, a scale space $L(x,y,\sigma)$ is produced by blurring the original image $I(x,y)$ with the gaussian function $G(x,y,\sigma)$.

$$ L(x,y,\sigma) = I(x,y) \ast G(x,y,\sigma) $$

where the gaussian function $G(x,y,\sigma)$ is defined as:

$$ G(x,y,\sigma) = \frac{1}{2 \pi \sigma^2} \cdot e^{-(x^2+y^2)/2\sigma^2} $$

The scale parameter $\sigma$ defines the ammount of blur, that is applied to the image $I(x,y)$.
To generate a scale space consisting of multiple images, the input image is progressively blurred by applying the gaussian function with an increasing scale parameter $\sigma$. The scale space is represented by five images next to an arrow in the image above, where the two scale spaces "first octave" and "next octave" are displayed.

Multiple octaves are created by downscaling the original image multiple times and repeating the scale space generation on each of these downscaled images. In the image above, two such octaves containing five increasingly blurry images are displayed.

Next the Difference of Gaussian (DoG) pyramid is calculated as the difference of two neighboring images in an octave. The DoG pyramid is displayed in the image above on the right.

### Searching for extrema
![SIFT Extrema][sift-extrema]  
Image: [Lowe, D.G. Distinctive Image Features from Scale-Invariant Keypoints][cite-sift-url]

In the two middle images of an octave, the algorithm searches for extrema by looking at each pixel and determining if it has the maximum or minimum value of it's neighboring 26 pixels. This step is repeated in every octave.

### Filtering and refining the keypoints
In the next step, the features found are examined using various stability conditions. For example, features that have a low contrast with respect to their neighboring pixels can be removed, as they are particularly susceptible to noise. In addition, the exact location of a feature is determined using a Taylor series.  
Lastly, keypoints that lie on edges have to be filtered by evaluating the curvature around the keypoint. 

### Caclulating the Orientation
![Histogram, divided in 10 degree bins][sift-histogram]  
Image: [Deepanshu Tyagi, Introduction to SIFT(Scale Invariant Feature Transform][cite-medium-sift]

In a defined region around the keypoint, the gradient orientations $\theta$ and magnitudes $m$ are calculated from the formulas below and the results are entered into a histogram with 36 10° bins, that can be seen in the image above. 

$$
\theta(x,y) = tan^{-1} \left( \frac{L(x,y+1) - L(x,y+1)}{L(x+1,y) - L(x-1,y)} \right)
$$

$$
m(x,y) = \sqrt{(L(x+1,y) - L(x-1,y))^2 + (L(x,y+1 - L(x,y-1))^2}
$$

The maximum bin is the orientation of the keypoint. If there is another bin, that is above 80% of the maximum bin, it is saved as a second keypoint with a different orientation.  
Keypoints can be discarded if no dominating orientation is found.

### Calculating the Descriptor
![SIFT Descriptor][sift-descriptor]  
Image: [Deepanshu Tyagi, Introduction to SIFT(Scale Invariant Feature Transform][cite-medium-sift]

A $16 \times 16$ grid is laid around the keypoint, which is divided into 16 $4 \times 4$ areas as displayed in the image above. For all 16 of the $4 \times 4$ areas, a new histogram of gradient orientations is calculated with 8 45° bins. It is important to note, that the gradient orientations are calculated relative to the orientation of the descriptor, that was calculated one step before.
The bins of all histograms are stored in a vector of the size $16 \cdot 8 = 128$, that is called the descriptor.

Since the orientations of the final 16 histograms were calculated relative to the descriptors orientation, the descriptor is invariant to rotation.

## Nearest Neighbor Search
The next step in the image matching pipeline is feature matching, which searches for similar descriptors in different images. Because the descriptors are represented by vectors, the similarity can be calculated with the l2-distance (or euclidian distance). 

### l2-Distance
The formula below shows how to calculate the l2-distance between the two descriptors $d^A$ from image A and $d^B$ from image B, where each descriptor has the dimensions $1 \times n$.

$$ l2 = \sqrt{\sum_{j=1}^n{(d_j^A - d_j^B)^2}} $$

The l2-distance is calculated for every descriptor in image A to every descriptor in image B.
The match between $d^A$ and $d^B$ with the lowest l2-distance is saved as best match with the distance $l2_1$, and the second lowest as $l2_2$.

### Ratio Test
To filter out matches, that lie too close to each other, a ratio test is carried out, where the distance between the best match and second best match has to be below the ratio threshold $rt$, otherwise the match is discarded.

$$ \frac{l2_1}{l2_2} < rt $$

### Mutual Matches
![Mutual matches between 2D-descriptors][sift-mutual-nn]  
Image: [Schürlein, Mirko][cite-mirko]

The matches found in the Nearest Neighbor Search don't have to be mutual as the image above shows. Here the descriptors are represented as blue and red dots in 2D-space and therefore have dimensions of $1 \times 2$. The descriptor $d^{A1}$ matches to $d^{B1}$, however both descriptors $d^{B1}$ and $d^{B2}$ match to $d^{A1}$. Therefore only $d^{A1}$, $d^{B1}$ is a mutual match, which has to be tested for by carrying out a Nearest Neighbor Search "in both directions".


## RANSAC
Geometric Transformation Estimation is the last step in the above Image Matching Pipeline and essential in order to compute 3D-Scans. However the Deep Feature Matching Architecture only aims to replace the feature detection, feature extraction and feature matching steps. Therefore a deeper analysis of the RANSAC-algorithm, that is used for Geometric Transformation Estimation, is not needed.


<p align="right"><a href="https://github.com/mirkosprojects/MeshroomDFM/wiki/Deep-Feature-Matching"><strong>Deep Feature Matching »</strong></a></p>

[classical-pipeline]: https://github.com/mirkosprojects/MeshroomDFM/blob/main/images/classical_pipeline.png
[sift-descriptor]: https://github.com/mirkosprojects/MeshroomDFM/blob/main/images/sift_descriptor.png
[sift-pyramid]: https://github.com/mirkosprojects/MeshroomDFM/blob/main/images/sift_gauß_pyramid.png
[sift-histogram]: https://github.com/mirkosprojects/MeshroomDFM/blob/main/images/sift_histogram.png
[sift-extrema]: https://github.com/mirkosprojects/MeshroomDFM/blob/main/images/sift_local_extrema.jpg
[sift-mutual-nn]: https://github.com/mirkosprojects/MeshroomDFM/blob/main/images/sift_mutual_nn.png
[cite-sift-url]: https://doi.org/10.1023/B:VISI.0000029664.99615.94
[cite-medium-sift]: https://medium.com/data-breach/introduction-to-sift-scale-invariant-feature-transform-65d7f3a72d40
[cite-mirko]: https://github.com/mirkosprojects