# Reading: Stride, Padding, and Convolution in PyTorch

Convolution is a core operation in convolutional neural networks. It helps a model identify visual patterns, such as lines, edges, and shapes. By understanding kernels, activation maps, stride, and padding, you can predict how a convolutional layer changes image size and troubleshoot shape errors in PyTorch models.

In this reading, you will explore convolution, PyTorch Conv2d layers, and how stride and zero padding affect activation map size.

These concepts work together as one shape-control system. The kernel determines what local pattern the layer looks for. Stride determines how the kernel moves. Padding determines whether the kernel can evaluate border areas. Together, these choices determine the activation map that flows into the next layer of the neural network.

## Convolution and shifted patterns

A simple image can be flattened into a vector, but that approach has a limitation. If the same object shifts slightly left or right, the high-intensity pixel values move to different vector positions. The image can contain the same pattern, but the vector representation can appear quite different.

Convolution addresses this problem by examining local neighborhoods of pixels. Instead of asking only where a pixel appears in the full image, convolution determines whether a local pattern appears in a smaller region. This local view helps detect features across different image locations.

To make this local pattern detection possible, convolution uses a small matrix called a kernel.

## Kernels and activation maps

A kernel is a small matrix of learned or specified values. During convolution, the kernel moves across the image. At each valid location, the operation multiplies each image value by the matching kernel value and adds the products together. The result becomes a value in the output matrix.

The output matrix is called an activation map. Its values show where the kernel responds strongly or weakly to the image pattern. For example, a vertical-edge kernel produces stronger responses where vertical edges appear. ![](https://cf-courses-data.s3.us.cloud-object-storage.appdomain.cloud/jXa5D7txdaRGgUaTsHGtKQ/310055060-convolution-creates-an-activation-map.png) _Figure 1. A kernel moves across local regions of the input image. Each multiply-and-add result produces a value in the activation map._

A bias term can also be added to the convolution output. In this context, the same bias value is broadcast to every element in the activation map.

## Create a basic convolution in PyTorch

In PyTorch, nn.Conv2d creates a two-dimensional convolutional layer. A basic single-channel example uses one input channel, one output channel, and a 3-by-3 kernel.

```py
import torch
import torch.nn as nn

conv = nn.Conv2d(in_channels=1, out_channels=1, kernel_size=3)

image = torch.zeros(1, 1, 5, 5)
image[0, 0, :, 2] = 1
image

z = conv
```

The image tensor shape follows the order: mini-batch, channels, height, and width. Here, the mini-batch size is 1, the image has 1 channel, and the image is 5 pixels by 5 pixels. Setting the middle column to 1 creates a line pattern in the image.

PyTorch randomly initializes convolution weights unless you assign values. In examples, kernel values are often set manually so you can observe how convolution responds to a pattern.

After you understand what the activation map represents, the next step is to predict its size. This matters because each later layer expects input tensors with compatible dimensions.

## Determine activation map size

The activation map size depends on the input size, kernel size, stride, and padding. Start with the simplest case: no padding and a stride of 1. If M is the image dimension and K is the kernel dimension, the output size is M minus K plus 1.

```py
Output size = M - K + 1
```

For a 4-by-4 image and a 2-by-2 kernel, the output size is 4 minus 2 plus 1, which equals 3. The activation map is therefore 3 by 3.

## Stride

The simplest output-size formula assumes the kernel moves one position at a time. Stride changes that movement.

Stride controls how far the kernel moves at each step. With a stride of 1, the kernel shifts one position at a time. With a stride of 2, the kernel shifts two positions at a time. Larger stride values usually reduce the height and width of the activation map because the kernel visits fewer locations.

In PyTorch, the stride value is set in the nn.Conv2d constructor. The original lesson first shows stride by itself before adding padding.

```py
conv_stride = nn.Conv2d(
    in_channels=1,
    out_channels=1,
    kernel_size=3,
    stride=2
)
```

![](https://cf-courses-data.s3.us.cloud-object-storage.appdomain.cloud/HqiV2nyfwpr-ekA8hjh9xQ/310055060-stride-controls-kernel-movement.png)

_Figure 2. With no padding, stride 1 produces more output positions than stride 2 because the kernel moves in smaller steps._

For a square input with image size M, kernel size K, padding P, and stride S, a common output-size formula is shown here:

```py
Output size = floor((M + 2P - K) / S + 1) 
```

When there is no padding, P equals 0. For a 4-by-4 image, a 2-by-2 kernel, and a stride of 2, the output size is floor((4 + 0 - 2) divided by 2, plus 1), which equals 2. The activation map is 2-by-2.

Stride controls how far the kernel moves. Padding controls the size of the input area before the kernel starts moving.

### Zero padding

Zero padding adds rows and columns of zeros around the image border before convolution begins. Padding changes the effective input size, giving you more control over the output size. Padding also helps the kernel evaluate edge and corner regions.

If the original image is M by M and padding equals 1, PyTorch adds one row of zeros at the top, one row at the bottom, one column on the left, and one column on the right. The padded dimension becomes M plus 2P. For a 4-by-4 image with padding 1, the padded image becomes 6 by 6.

```py
conv_padded = nn.Conv2d(
    in_channels=1,
    out_channels=1,
    kernel_size=3,
    stride=2,
    padding=1
)
```

![](https://cf-courses-data.s3.us.cloud-object-storage.appdomain.cloud/s0-qAm9jQ0nopHuaYpgNFQ/310055060-zero-padding-adds-a-border-before-convolution.png)

_Figure 3. Padding adds a zero-valued border. The convolution then moves across the padded input using the selected stride._

The padding parameter belongs in the Conv2d constructor. In this example, PyTorch pads the input before applying the convolution. The stride parameter then controls how far the kernel moves across the padded image.

## Putting the concepts together

In practice, you rarely think about kernel size, stride, and padding separately. You use them together to design the shape of the output tensor.

Kernel size determines the local window that the convolution examines. Stride determines how far the kernel moves after each operation. Padding determines how many zero-valued border pixels are added before the kernel moves. Together, these parameters determine the height and width of the activation map.

These shape calculations matter because later layers expect compatible tensors. When a PyTorch model produces a shape error, checking kernel size, stride, and padding is a fast way to identify the cause.

## Recap

In this reading, you learned that:

- Convolution applies a kernel to local regions of an image to produce an activation map
- You can broadcast a bias term across every element of the activation map.
- Without padding and with stride 1, the output size is M minus K plus 1.
- Stride controls kernel movement and usually reduces output dimensions when the stride is larger than 1.
- Zero padding adds border zeros and gives you more control over convolution output size.
