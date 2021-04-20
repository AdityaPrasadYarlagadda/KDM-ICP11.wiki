In this assignment, I have learned how to build a CNN model and defining a data set and adding hyperparameters to it.

I have used **cifar10** dataset to it. Cifar10 contains all the color images and in 32x32 format.
For this first i have imported all required libraries.
[img1]

Later we will normalize images for better results and reshape it.
[img2]

as per below i haved below hyperparametrs like strides, kernel_size, padding, num_filters, filter_size.

**Strides** - It Modifies amount of movement over image. For Example strides is 1 means it moves filter one pixel at a time.

**Kernel_size** - It Defines no of filters in input.

**Padding** - No of pixels to be added to image.

**Num_filters** - It defines no of neurons.

**Filter_size** - Filters detect spatial patterns such as edges in an image by detecting changes in intensity values.

[img3]

We need to compile the model and we are using adam optimizer for it.
[img4]

After traing the model we got accuracy 65%
[ing5]
[img6]

From the below images we can see prediction for first 12 images.
[img7]

youtube link
 

