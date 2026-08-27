# Image Blurring using Average Filters
## Input output image
https://github.com/lavanyagudi2-byte/cla3/blob/0d28fede804c4aa1c9f75c3213380ed9b224888f/input_image.jpg

## Aim
To demonstrate the effect of image blurring using different sized averaging filters.

## Software Used
- Python
- Google Colab
- OpenCV
- NumPy
- Matplotlib

## Theory
Image blurring, also called image smoothing, is used to reduce noise and soften sharp details in an image.

An averaging filter replaces each pixel with the average value of its neighboring pixels.

This program uses:
- 3×3 Average Filter
- 5×5 Average Filter
- 7×7 Average Filter

As the filter size increases, the image becomes more blurred and smoother.

## Input
The input image used is:

`rose.avif`

The image should be uploaded to the `/content/` directory in Google Colab.

## Method
1. Read the input image in grayscale.
2. Create 3×3, 5×5, and 7×7 averaging kernels.
3. Apply the filters using OpenCV's `filter2D()` function.
4. Display the original and blurred images for comparison.

## Output
The program displays four images:

1. Original Image
2. Average Filter (3×3)
3. Average Filter (5×5)
4. Average Filter (7×7)

## Result
The image is successfully blurred using different averaging filter sizes.

The **3×3 filter** produces less blur, while the **5×5 and 7×7 filters** produce progressively stronger smoothing and blurring effects.
