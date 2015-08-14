Welcome to the PBM_Image_ReadWrite wiki!

#Read and Write a PBM binary image in C using Visual Studio 2013.

## What does the module do?
The Image read and write module works for binary Portable Bit map (P4) images. It makes no use of external image processing libraries. As students, a lot of time we are expected to write a code without the use of external packages /libraries.This is also mostly true if we are writing code that ends up on an embedded system. This code was aimed at PBM images because my bigger objective is to perform Morphological Thinning on an image (a code equivalent to [BWMorph](http://www.mathworks.com/help/images/ref/bwmorph.html) ). 
The input image for the morphological thinning module has to be a binary image.

##Input and Output
The input and output arguments are entered in VS command line.
Project name (right click)->properties->Configuration properties->Debugging->Command Arguments.
Output will be stored in the same project folder.

###Viewing PBM images:
Can be done using Photoshop,XnView,MATLAB etc.  
In MATLAB, the commands to display the image would be in two simple lines    
Image name = imread('output.pbm')     
imshow(Image Name);

##Extension of the module.
This module can be easily extended to PPM and PGM images.   
The difference would lie in the values we look for while we parse the header and the the way we deal with the packed bits.  
The value of bpp(bits per plane ) would change from 1 (for binary) to 8 (PGM) and 24(PPM).

####Source for images :[Image Source](http://people.sc.fsu.edu/~jburkardt/data/pbma/pbma.html)
####More on PBM image formats :[PBM format  Information](http://netpbm.sourceforge.net/doc/pbm.html)

