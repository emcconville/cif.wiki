CIAffineClamp
-------------
Performs an affine transform on a source image and then clamps the pixels at the edge of the transformed image, extending them outwards. This filter performs similarly to the CIAffineTransform filter except that it produces an image with infinite extent. You can use this filter when you need to blur an image but you want to avoid a soft, black fringe along the edges.

 -inputImage [&lt;image&gt;](../types/image.md) : The image to use as an input image. For filters that also use a background image, this is the foreground image.
 -inputTransform [&lt;affinetransform&gt;](../types/affinetransform.md) : The transform to apply to the image. \[Default &lt;NSAffineTransform&gt;\]

