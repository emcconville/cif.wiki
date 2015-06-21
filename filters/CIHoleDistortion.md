CIHoleDistortion
----------------
Creates a circular area that pushes the image pixels outward, distorting those pixels closest to the circle the most.

 -inputImage [&lt;image&gt;](../types/image.md) : The image to use as an input image. For filters that also use a background image, this is the foreground image.
 -inputRadius [&lt;number&gt;](../types/number.md) : The radius determines how many pixels are used to create the distortion. The larger the radius, wider the extent of the distortion. \[Default 150]
 -inputCenter [&lt;vector&gt;](../types/vector.md) : The x and y position to use as the center of the distortion. \[Default 150,150]

