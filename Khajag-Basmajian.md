**Filtered Image**

Filtered image grabs the image with CoreImage.CIimage then passes in the filter to the CIFilter method. The method will run a loop on the images pixel by pixel and change the RGB values to the required values for the filter specified. 

**Rotate Image**

RotateImage has three methods rotateRight, rotateLeft and mirror. Rotateright and rotateleft will get the orientation of the current image and change it to whichever orientation we want to set it too. The pixels in an image are essentially a large matrix. When performing various rotations we are transposing the matrix. The method it calls will run a for loop through the pixels in the image and individually rotate each pixel within a graph space. This will return a rotated image in total. The mirror method does the same thing but essentially changes the orientation to the opposite. The method will get each pixel and change its values in a graph space which will mirror the image.
