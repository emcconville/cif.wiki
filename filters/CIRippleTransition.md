CIRippleTransition
------------------
Transitions from one image to another by creating a circular wave that expands from the center point, revealing the new image in the wake of the wave.

 -inputTargetImage [&lt;image&gt;](../types/image.md) : The target image for a transition.
 -inputTime [&lt;number&gt;](../types/number.md) : The parametric time of the transition. This value drives the transition from start (at time 0) to end (at time 1). \[Default 0]
 -inputWidth [&lt;number&gt;](../types/number.md) : The width of the ripple. \[Default 100]
 -inputExtent [&lt;vector&gt;](../types/vector.md) : A rectangle that defines the extent of the effect. \[Default 0,0,300,300]
 -inputScale [&lt;number&gt;](../types/number.md) : A value that determines whether the ripple starts as a bulge (higher value) or a dimple (lower value). \[Default 50]
 -inputCenter [&lt;vector&gt;](../types/vector.md) : The x and y position to use as the center of the effect \[Default 150,150]
 -inputShadingImage [&lt;image&gt;](../types/image.md) : An image that looks like a shaded sphere enclosed in a square image.
 -inputImage [&lt;image&gt;](../types/image.md) : The image to use as an input image. For filters that also use a background image, this is the foreground image.

