The Classical Feature Matching Pipeline has certain problems with high image noise and images, where the exposure varies drastically.
Another possible failure point of the classical pipeline lies in the architecture of the pipeline itself, where certain independent algorithms are run independently from each other. This means, that errors are multiplied by the subsequent steps in the pipeline.

In recent years, a new concept of Deep Feature Matching has been proposed and researched, where the superior semantic capabilities of the deeper layers in convolutional neural networks are used to make matches more robust against factors such as noise and exposure variation and the lower layers are used to refine the features in pixel-coordinates.
The Deep Feature Matching algorithm proposes an all-in-one solution, where feature extraction and feature matching are merged into one step, therefore reducing the number of factors, where errors can occur.

The following section of this wiki examines the paper "DFM: A performance baseline for Deep Feature Matching" in order to determine, if it is viable for the proposed application. Some experiments with noisy images and different algorithms will be carried out.

# Architecture
The DFM algorithm uses a pretrained VGG-19 convolutional neural network, which consists of 16 convolutional layers and three fully connected layers. Since the aim of the feature matching algorithm is not object detection, only the first five convolutional layers are used for DFM.

First the images A and B, that should be matched are propagated through the network and the feature maps at each layer are extracted. We call the feature maps $F_A^L$ and $F_B^L$, where L stands for the corresponding layer of the feature map.
Each of the feature maps consists of multiple 2D-matrices (images), that correspond to the activations of the input image at a specific layer.
Next a Dense Nearest Neighbour Search (DNNS) is carried out in the deepest (5th) layer of the network. Here, potential matches are calculated, by calculated their l2-distance.