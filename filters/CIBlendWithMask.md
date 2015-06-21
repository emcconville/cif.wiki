CIBlendWithMask
---------------
Uses values from a grayscale mask to interpolate between an image and the background. When a mask green value is 0.0, the result is the background. When the mask green value is 1.0, the result is the image.

 -inputMaskImage [&lt;image&gt;](../types/image.md) : A grayscale mask. When a mask value is 0.0, the result is the background. When the mask value is 1.0, the result is the image.
 -inputImage [&lt;image&gt;](../types/image.md) : The image to use as an input image. For filters that also use a background image, this is the foreground image.
 -inputBackgroundImage [&lt;image&gt;](../types/image.md) : The image to use as a background image.

