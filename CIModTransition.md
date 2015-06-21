CIModTransition
---------------
Transitions from one image to another by revealing the target image through irregularly shaped holes.

- \-inputTime [&lt;number&gt;](number) : The parametric time of the transition. This value drives the transition from start (at time 0) to end (at time 1). \[Default 0]
- \-inputTargetImage [&lt;image&gt;](image) : The target image for a transition.
- \-inputAngle [&lt;number&gt;](number) : The angle of the mod hole pattern. \[Default 2]
- \-inputCompression [&lt;number&gt;](number) : The amount of stretching applied to the mod hole pattern. Holes in the center are not distorted as much as those at the edge of the image. \[Default 300]
- \-inputCenter [&lt;vector&gt;](vector) : The x and y position to use as the center of the effect \[Default 150,150]
- \-inputRadius [&lt;number&gt;](number) : The radius of the undistorted holes in the pattern. \[Default 150]
- \-inputImage [&lt;image&gt;](image) : The image to use as an input image. For filters that also use a background image, this is the foreground image.

