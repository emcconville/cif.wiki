CIPageCurlTransition
--------------------
Transitions from one image to another by simulating a curling page, revealing the new image as the page curls.

 -inputTargetImage [&lt;image&gt;](../types/image.md) : The target image for a transition.
 -inputTime [&lt;number&gt;](../types/number.md) : The parametric time of the transition. This value drives the transition from start (at time 0) to end (at time 1). \[Default 0]
 -inputAngle [&lt;number&gt;](../types/number.md) : The angle of the curling page. \[Default 0]
 -inputExtent [&lt;vector&gt;](../types/vector.md) : The extent of the effect. \[Default 0,0,300,300]
 -inputShadingImage [&lt;image&gt;](../types/image.md) : An image that looks like a shaded sphere enclosed in a square image.
 -inputBacksideImage [&lt;image&gt;](../types/image.md) : The image that appears on the back of the source image, as the page curls to reveal the target image.
 -inputRadius [&lt;number&gt;](../types/number.md) : The radius of the curl. \[Default 100]
 -inputImage [&lt;image&gt;](../types/image.md) : The image to use as an input image. For filters that also use a background image, this is the foreground image.

