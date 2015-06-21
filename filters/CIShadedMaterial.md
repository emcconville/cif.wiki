CIShadedMaterial
----------------
Produces a shaded image from a height field. The height field is defined to have greater heights with lighter shades, and lesser heights (lower areas) with darker shades. You can combine this filter with the CIHeightFieldFromMask filter to produce quick shadings of masks, such as text.

 -inputImage [&lt;image&gt;](../types/image.md) : The image to use as an input image. For filters that also use a background image, this is the foreground image.
 -inputScale [&lt;number&gt;](../types/number.md) : THe scale of the effect. The higher the value, the more dramatic the effect. \[Default 10]
 -inputShadingImage [&lt;image&gt;](../types/image.md) : The image to use as the height field. The resulting image has greater heights with lighter shades, and lesser heights (lower areas) with darker shades.

