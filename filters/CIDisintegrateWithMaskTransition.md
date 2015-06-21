CIDisintegrateWithMaskTransition
--------------------------------
Transitions from one image to another using the shape defined by a mask.

 -inputTime [&lt;number&gt;](../types/number.md) : The parametric time of the transition. This value drives the transition from start (at time 0) to end (at time 1). \[Default 0]
 -inputTargetImage [&lt;image&gt;](../types/image.md) : The target image for a transition.
 -inputMaskImage [&lt;image&gt;](../types/image.md) : An image that defines the shape to use when disintegrating from the source to the target image.
 -inputShadowOffset [&lt;vector&gt;](../types/vector.md) : The offset of the shadow created by the mask. \[Default 0,-10]
 -inputShadowDensity [&lt;number&gt;](../types/number.md) : The density of the shadow created by the mask. \[Default 0.65]
 -inputShadowRadius [&lt;number&gt;](../types/number.md) : The radius of the shadow created by the mask. \[Default 8]
 -inputImage [&lt;image&gt;](../types/image.md) : The image to use as an input image. For filters that also use a background image, this is the foreground image.

