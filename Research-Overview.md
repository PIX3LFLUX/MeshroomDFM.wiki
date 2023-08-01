# About this Project
The goal of this research is to find a new feature extraction and feature matching algorithm, that can produce better matches for noisy images.
This was proposed in order to generate better 3D-Scans with the [HSKAnner][hskanner-url], a 3D-Scanning Rig that uses Raspberry Pi Cameras and a network of Raspberry Pis for capturing images.

Part of this research was dedicated to evaluating the architecture and results of the Deep Feature Matching Algorithm [DFM: A Performance Baseline for Deep Feature Matching][dfm-url] in order to conclude, if it would be a viable alternative to existing feature matching algorithms.  
The second part of this project focuses on the implementation of the algorithm into the photogrammetry program Meshroom and acts as a Developer Documentation to guide you through the process of implementing your own Feature Matching algorithm into Meshroom.

## Photogrammetry
Photogrammetry is a highly researched topic. As part of the image processing algorithms, it has many applications, such as the creation of 3D-Scans.
Part of the currently used algorithms date back many years, where only incremental improvements have been made in many of them.

In order to analyze ways to improve on these highly optimized and researched algorithms, this Wiki will first take a look at the classical Image Matching / Photogrammetry Pipeline and later propose research and evaluation of newer Deep Feature Matching algorithms.

<p align="right"><a href="https://github.com/mirkosprojects/MeshroomDFM/wiki/Classical-Feature-Matching"><strong>Classical Feature Matching »</strong></a></p>

[hskanner-url]: https://github.com/PIX3LFLUX/HSKAnner/tree/master#:~:text=Insights-,HSKAnner,-Public
[dfm-url]: https://github.com/ufukefe/DFM