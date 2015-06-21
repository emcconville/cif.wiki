CIColorMatrix
-------------
Multiplies source color values and adds a bias factor to each color component.

 -inputImage [&lt;image&gt;](../types/image.md) : The image to use as an input image. For filters that also use a background image, this is the foreground image.
 -inputBiasVector [&lt;vector&gt;](../types/vector.md) : A vector that's added to each color component. \[Default 0,0,0,0]
 -inputRVector [&lt;vector&gt;](../types/vector.md) : The amount of red to multiply the source color values by. \[Default 1,0,0,0]
 -inputAVector [&lt;vector&gt;](../types/vector.md) : The amount of alpha to multiply the source color values by. \[Default 0,0,0,1]
 -inputBVector [&lt;vector&gt;](../types/vector.md) : The amount of blue to multiply the source color values by. \[Default 0,0,1,0]
 -inputGVector [&lt;vector&gt;](../types/vector.md) : The amount of green to multiply the source color values by. \[Default 0,1,0,0]

