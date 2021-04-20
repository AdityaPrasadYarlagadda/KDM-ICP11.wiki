In this assignment, I have learned how to build a CNN model and defining a data set and adding hyperparameters to it.

I have used **cifar10** dataset to it. Cifar10 contains all the color images and in 32x32 format.
For this first i have imported all required libraries.

![](https://github.com/AdityaPrasadYarlagadda/KDM-ICP11/blob/main/Documents/img1.PNG)

Later we will normalize images for better results and reshape it.
![](https://github.com/AdityaPrasadYarlagadda/KDM-ICP11/blob/main/Documents/img2.PNG)

as per below i haved below hyperparametrs like strides, kernel_size, padding, num_filters, filter_size.

**Strides** - It Modifies amount of movement over image. For Example strides is 1 means it moves filter one pixel at a time.

**Kernel_size** - It Defines no of filters in input.

**Padding** - No of pixels to be added to image.

**Num_filters** - It defines no of neurons.

**Filter_size** - Filters detect spatial patterns such as edges in an image by detecting changes in intensity values.

![](https://github.com/AdityaPrasadYarlagadda/KDM-ICP11/blob/main/Documents/img3.PNG)

We need to compile the model and we are using adam optimizer for it.
![](https://github.com/AdityaPrasadYarlagadda/KDM-ICP11/blob/main/Documents/img4.PNG)

After traing the model we got accuracy 65%
![](https://github.com/AdityaPrasadYarlagadda/KDM-ICP11/blob/main/Documents/img5.PNG)
![](https://github.com/AdityaPrasadYarlagadda/KDM-ICP11/blob/main/Documents/img6.PNG)

From the below images we can see prediction for first 12 images.
![](https://github.com/AdityaPrasadYarlagadda/KDM-ICP11/blob/main/Documents/img7.PNG)

[Youtube](https://youtu.be/DpBOpCY6hf8)
 

