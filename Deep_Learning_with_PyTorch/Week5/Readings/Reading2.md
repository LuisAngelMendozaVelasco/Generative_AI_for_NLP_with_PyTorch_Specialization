# Reading: ResNet18 and Image Classification

## Introduction

Deep learning has transformed how machines understand images, enabling applications such as object recognition, medical imaging, and autonomous systems. At the heart of many of these advances are convolutional neural networks (CNNs), which learn to extract meaningful patterns from visual data. Among these models, ResNet18 stands out as a practical and widely adopted architecture that balances simplicity, efficiency, and performance.

This reading introduces ResNet18, explains its architecture, and explores why it is commonly used in image classification tasks.

## ResNet18

ResNet18 is one of the most widely used deep learning models for image classification. It belongs to the family of Residual Networks (ResNets), which were introduced to address challenges in training deep neural networks. Despite having a relatively simple architecture compared to larger models, ResNet18 offers strong performance and is often used as a reliable starting point for many computer vision tasks.

In this reading, we explore the structure of ResNet18, understand how it fits into image classification workflows, and examine why it is commonly used as a default model.

## Overview of ResNet18 architecture

ResNet18 is a deep convolutional neural network consisting of 18 layers. Its architecture is designed to efficiently learn hierarchical features from images, starting from simple patterns such as edges and textures and progressing to more complex structures such as shapes and objects.

The key innovation in ResNet18 is the use of residual connections, also known as skip connections. These connections allow information to bypass certain layers and flow directly to later layers.

This design helps address a common problem in deep networks known as the vanishing gradient problem, where gradients become very small during training, making it difficult for the model to learn effectively.

![ResNet18 residual connections](https://cf-courses-data.s3.us.cloud-object-storage.appdomain.cloud/CP4EFTkB2rJVlAREnN-Kxg/ResNet18%20architecture.png) ![ResNet Architecture](https://cf-courses-data.s3.us.cloud-object-storage.appdomain.cloud/cSxTvtTGgytsQ_JUhFwXCA/ResNet18%20architecture%202.png)

## Residual blocks and skip connections

At the core of ResNet18 are residual blocks, which form the building units of the network.

Each residual block consists of convolutional layers, activation functions, and a shortcut (skip) connection.

Instead of learning a direct mapping from input to output, the network learns a residual function, representing the difference between the input and the desired output. The input is then added back to the output of the block.

This simple addition allows gradients to flow more easily during training and helps stabilize learning. As a result, residual connections make it possible to train deeper networks without degradation in performance.

![Diagram with two panels, the left shows residual blocks without skip connection, and then right show residual blocks with skip connection.](https://cf-courses-data.s3.us.cloud-object-storage.appdomain.cloud/sRUQXN2lKSp2-6our9DrtA/ResNet18%20architecture%203.png)

## Layer organization in ResNet18

ResNet18 is organized into several stages that progressively transform the input image into a meaningful representation.

Initial convolution layer The network begins with a convolutional layer that processes the input image and extracts low-level features such as edges and gradients.

Residual block groups The model contains multiple groups of residual blocks, each operating at different levels of abstraction. As we move deeper into the network, feature maps become smaller in spatial size while feature depth (number of channels) increases.

Feature extraction layers These layers progressively refine the representation of the image, capturing increasingly complex patterns and structures.

Final classification layer The final layer is typically a fully connected layer that maps the extracted features to output classes.

This hierarchical organization allows the model to learn increasingly complex representations of input images.

![ResNet18 layer organization.](https://cf-courses-data.s3.us.cloud-object-storage.appdomain.cloud/X2ww44mRJA2Ti9Ui6hkKbA/Layer%20organization%20in%20ResNet18.png) ![Three examples of ResNet18 outup. Low level features, mid level features, and high level features.](https://cf-courses-data.s3.us.cloud-object-storage.appdomain.cloud/oKYKKAsA2GpKSmDxe7KdwA/Layer%20organization%20in%20ResNet18%202.png)

## ResNet18 in image classification workflows

ResNet18 plays an important role in modern image classification pipelines and is commonly used in two main ways.

**1\. Feature extraction**

In this approach, ResNet18 is used as a fixed feature extractor. The early layers capture general features such as edges, textures, and shapes, which can then be passed to another classifier.

The pretrained weights remain unchanged, making this method especially useful when working with smaller datasets or limited computational resources.

**2\. Fine-tuning**

In fine-tuning, the model is adapted to a specific task. The pretrained model is initialized with weights learned from large datasets, some or all layers are updated during training, and the final classification layer is replaced to match the new task.

Fine-tuning allows the model to specialize while still benefiting from previously learned representations.

## Why ResNet18 is a strong default model

ResNet18 is widely used as a starting point in image classification tasks for several reasons.

**Balanced complexity** It is deep enough to capture meaningful patterns without becoming difficult to train.

**Efficient training** Residual connections improve gradient flow, leading to more stable and faster training.

**Pretrained availability** ResNet18 is commonly available with pretrained weights, enabling quick setup for new tasks.

**Good generalization** It performs well across a wide range of datasets and applications.

**Lower computational cost** Compared to larger models such as ResNet50 or ResNet101, ResNet18 requires less memory and computation.

Because of these advantages, ResNet18 is often used as a baseline model before experimenting with more complex architectures.

## Summary

ResNet18 is a deep convolutional neural network designed for image classification. Its defining feature is the use of residual blocks with skip connections, which improve gradient flow and enable efficient training of deep models.

The architecture consists of convolutional layers, grouped residual blocks, and a final classification layer. In practice, it is commonly used either as a feature extractor or through fine-tuning for specific tasks.

Due to its balance of performance, efficiency, and simplicity, ResNet18 is widely regarded as a strong default model for many computer vision applications.
