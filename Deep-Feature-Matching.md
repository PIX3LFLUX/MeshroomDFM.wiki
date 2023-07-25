The Classical Feature Matching Pipeline has certain problems with high image noise and images, where the exposure varies drastically.
Another possible failure point of the classical pipeline lies in the architecture of the pipeline itself, where certain independent algorithms are run independently from each other. This means, that errors are multiplied by the subsequent steps in the pipeline.

In recent years, a new concept of Deep Feature Matching has been proposed and researched, where the superior semantic capabilities of the deeper layers in convolutional neural networks are used to make matches more robust against factors such as noise and exposure variation and the lower layers are used to refine the features in pixel-coordinates.
The Deep Feature Matching algorithm proposes an all-in-one solution, where feature extraction and feature matching are merged into one step, therefore reducing the number of factors, where errors can occur.

The following section of this wiki examines the paper "DFM: A performance baseline for Deep Feature Matching" in order to determine, if it is viable for the proposed application. Some experiments with noisy images and different algorithms will be carried out.

# Architecture
![Architecture of the DFM algorithm][dfm-architecture]
The DFM algorithm uses a pretrained VGG-19 convolutional neural network, which consists of 16 convolutional layers and three fully connected layers. Since the aim of the feature matching algorithm is not object detection, only the first five convolutional layers are used for DFM.

## Stage 1

### Generating the Feature Maps
First the images A and B, that should be matched are propagated through the network and the feature maps at each layer are extracted. We call the feature maps $F_A^L$ and $F_B^L$, where L stands for the corresponding layer of the feature map.
Each of the feature maps consists of multiple 2D-matrices (images), that correspond to the activations of the input image at a specific layer.

### Dense Nearest Neighbor Search (DNNS)
Next a Dense Nearest Neighbor Search (DNNS) is carried out in the deepest (5th) layer of the network. Here, potential matches are found, by calculating the l2-distance between feature points from image A and feature points from image B as follows.
1. Take a feature point from image A.
2. Calculate the l2-distance between this feature point and every feature point in image B.
3. Keep the feature points with the lowest l2-distance (best match) and the second lowest l2-distance (2nd best match).
4. Repeat steps 1-3 for every feature point in image A.

### Ratio Test
After finding all possible matching features, the features are filtered by carrying out a ratio test between the best and second best matches. If the ratio between best match and second best match is below a certain threshold, the match is kept, otherwise it's discarded.

### Hierarchial Refinement
![Hierarchial refinement of feature matches][hierarchial-refinement]
Since the features have been extracted in the lowest layer, the resolution and therefore positioning of these features is very poor. The original image has been downsampled by the factor 16 in the fifth image, therefore we need to refine these original matches.
In order to do that, for every feature point, the area in the layer above is selected, that influences that feature point. Since the image is downsampled by 2x2 max pooling layers, this area is always 4 pixels.

In this area, DNNS is carried out again.
This can have three possible outcomes, that can be observed in the illustration above on the right side. 
1. The match is refined and propagates another layer up (purple and green matches)
2. The match is discarded (yellow match)
3. The match is split into multiple matches (blue match)

## Stage 0
The above described architecture didn't yield satisfying results for images, that are very twisted or distorted as the author DESCRIBES.
Therefore, they propose the two stage approach, where another stage is added before Stage 1.

### Generating the Feature Maps
First the images A and B are propagated through the network and the feature maps $F_A^L$ and $F_B^L$ are extracted, as described in Stage 0.

### Dense Nearest Neighbor Search
Afterwards, a DNNS is carried out in the fifth layer to generate the initial matches as described in Stage 0.

### Ratio Test
As in Stage 0, a ratio test is used to filter the matches.

### Generating an initial Geometric Transformation Estimation
Hierarchial refinement is not used in the Stage 0, instead an approximate geometric transformation is produced, by using the `cv.findHomography` function from the OpenCV library. With this approximate geometric transformation, the initial image B can be warped into an image B', which now approximately lays on image A.

The Stage 1 can now be used with the warped Image B', which according to the AUTHORS results in a better matching performance.

## Two Stage Approach
The algorithm can be run in one of the two following configurations.
* **Stage 0 & Stage 1:** Promises better performance for images, that are very distorted or twisted.
* **Stage 1:** Is generally faster and yields similar performance for images, that are good aligned.

<p align="right"><a href="https://github.com/mirkosprojects/MeshroomDFM/wiki/Meshroom-Overview"><strong>Meshroom »</strong></a></p>

[dfm-architecture]: https://github.com/mirkosprojects/MeshroomDFM/blob/main/images/dfm_architecture.png
[hierarchial-refinement]: https://github.com/mirkosprojects/MeshroomDFM/blob/main/images/hierarchial_refinement.png