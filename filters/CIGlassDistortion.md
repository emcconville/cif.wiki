CIGlassDistortion
-----------------
Distorts an image by applying a glass-like texture. The raised portions of the output image are the result of applying a texture map.

 -inputImage [&lt;image&gt;](../types/image.md) : The image to use as an input image. For filters that also use a background image, this is the foreground image.
 -inputScale [&lt;number&gt;](../types/number.md) : The amount of texturing of the resulting image. The larger the value, the greater the texturing. \[Default 200]
 -inputTexture [&lt;image&gt;](../types/image.md) : A texture to apply to the source image.
 -inputCenter [&lt;vector&gt;](../types/vector.md) : The x and y position to use as the center of the distortion. \[Default 150,150]

