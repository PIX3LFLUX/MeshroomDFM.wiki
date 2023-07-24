Photogrammetry is a highly researched topic. As part of the image processing algorithms, it has many applications, such as the creation of 3D-Scans.
Part of the currently used algorithms date back many years, where only incremental improvements have been made in many of them.

In order to analyze ways to improve these highly optimized and researched algorithms, this Wiki will first take a look at the classical Image Matching / Photogrammetry Pipeline and later propose research and evaluation of newer Deep Feature Matching algorithms.

# Image Matching Pipeline
The Image Matching Pipeline is the part of the Photogrammetry program, that searches for the relative position of images to each other. This pipeline consists of multiple independent algorithms, each of which can be exchanged or differently parameterized.
Photogrammetry programs such as AliceVision Meshroom can use additional algorithms, which together with the Image Matching Pipeline results in the Photogrammetry Pipeline.
Let's first take a look at the classical Image Matching Pipeline

## Image Matching Pipeline
The Image Matching Pipeline is split into four steps as displayed in Image 1; Feature Detection / Feature Extraction, Feature Description, Feature Matching, Geometric Transformation Estimation.
The concept lies in the detection of corners and edges, which can be used as feature points.

### Edges
TODO: Description of edges

### Corners
TODO: Description of corners

### Feature Detection / Feature Extraction and Feature Description
The Feature Detection algorithm searches for edges and corners in the given images, as described above.
Todays most used algorithm is called Scale Invariant Feature Transform (SIFT), which was initially proposed by David G. Lowe in XX.XX.XXX.
In order for the algorithm to be used effectively in Photogrammetry, the following key-performance-indicators have to be met:
* Scale Independent
* Robust against image noise
* More KPIs


