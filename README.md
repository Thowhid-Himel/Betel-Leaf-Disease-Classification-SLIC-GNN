This repository presents a hybrid deep learning framework for Betel Leaf Disease Classification using Simple Linear Iterative Clustering (SLIC) Superpixels and a Graph Attention Network (GAT). The project aims to improve the accuracy and efficiency of plant disease detection by transforming conventional image data into graph-structured representations that better preserve the irregular boundaries of disease lesions.

Unlike traditional Convolutional Neural Networks (CNNs), which process images as fixed pixel grids, this approach first segments each betel leaf image into 100 meaningful superpixels using the SLIC algorithm. A pre-trained ResNet18 model extracts deep visual features from the images, and these features are assigned to graph nodes representing the superpixels. Spatially adjacent superpixels are connected as graph edges, creating a topological graph that captures the structural relationships within the leaf. Finally, a multi-head Graph Attention Network (GAT) performs disease classification by dynamically focusing on the most informative regions of the graph.

The model classifies betel leaf images into four categories:

Healthy Leaf
Bacterial Leaf Disease
Fungal Brown Spot Disease
Dried Leaf

The proposed architecture achieved 97% test accuracy with excellent precision, recall, F1-score, and ROC-AUC performance, demonstrating the effectiveness of graph-based learning for agricultural image analysis. By reducing computational redundancy and emphasizing disease-relevant regions, this method offers a lightweight and scalable solution suitable for future deployment on edge devices and mobile applications.

This repository includes data preprocessing, SLIC superpixel segmentation, graph construction, model implementation using PyTorch Geometric, training and evaluation scripts, and performance visualization. It is intended for researchers, students, and developers interested in Graph Neural Networks (GNNs), computer vision, precision agriculture, and plant disease detection.
