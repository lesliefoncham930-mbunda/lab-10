# lab-10
# Low-Light Image Enhancement Using Deep Learning

## Project Overview

This project demonstrates how deep learning can be used to improve images captured in low-light conditions. I used the pretrained **Learning to See in the Dark** network to enhance a dark and noisy image without having to download the large SID dataset or train a model from scratch.

The main goal was to experiment with an existing deep learning model, understand how it processes low-light images, and make an additional improvement to its output.

## Tools and Technologies

- MATLAB
- Deep Learning Toolbox
- Image Processing Toolbox
- Pretrained Learning to See in the Dark network

## How the Project Works

The project follows these steps:

1. Download and load the pretrained low-light enhancement network.
2. Read my own input image (`Example_03.png`).
3. Resize the image and prepare it for processing.
4. Simulate low-light conditions by reducing brightness and adding Gaussian noise.
5. Pass the prepared image through the pretrained network.
6. Display and compare the original image, dark image, network output, and final enhanced result.
7. Save the processed images and comparison figure in a `results` folder.

## My Own Improvement

To make this project more than just an implementation of the pretrained model, I added an extra image-processing stage.

After obtaining the network output, I applied two MATLAB image enhancement techniques:

**1. Contrast Adjustment (`imadjust`)**

I used `imadjust` to improve the contrast and brightness distribution of the enhanced image. This helps make important details more visible.

**2. Image Sharpening (`imsharpen`)**

I applied `imsharpen` to improve edge definition and make the final image appear clearer.

Combining these two techniques with the pretrained network gave me an opportunity to experiment with how traditional image-processing methods can complement deep learning.

## Project Results

The project generates the following images:

| Image | Description |
|---|---|
| `1_input.png` | Original input image |
| `2_dark_noisy.png` | Image after simulating low-light conditions and noise |
| `3_network_output.png` | Output produced by the pretrained network |
| `4_enhanced_final.png` | Final result after contrast adjustment and sharpening |
| `comparison.png` | Visual comparison of all processing stages |

## What I Learned

Through this project, I learned how pretrained deep learning models can be applied to practical image-processing problems without training a network from the beginning.

I also gained experience using MATLAB functions to adjust image contrast, reduce the visual effects of poor lighting, and sharpen image details.

One important lesson was that deep learning and traditional image-processing techniques can work together to improve image quality.

## Conclusion

This project helped me understand the practical application of deep learning in image enhancement. My additional contribution was applying `imadjust` and `imsharpen` to the pretrained network's output to further improve its appearance.

It also strengthened my understanding of MATLAB, image processing, and the use of pretrained neural networks.

---

**Author:** Leslie Mbunda  
**Project:** Low-Light Image Enhancement  
**Platform:** MATLAB
