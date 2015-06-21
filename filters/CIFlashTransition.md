CIFlashTransition
-----------------
Transitions from one image to another by creating a flash. The flash originates from a point you specify. Small at first, it rapidly expands until the image frame is completely filled with the flash color. As the color fades, the target image begins to appear.

 -inputTargetImage [&lt;image&gt;](../types/image.md) : The target image for a transition.
 -inputTime [&lt;number&gt;](../types/number.md) : The parametric time of the transition. This value drives the transition from start (at time 0) to end (at time 1). \[Default 0]
 -inputColor [&lt;color&gt;](../types/color.md) : The color of the light rays emanating from the flash. \[Default #FFCC99]
 -inputStriationStrength [&lt;number&gt;](../types/number.md) : The strength of the light rays emanating from the flash. \[Default 0.5]
 -inputExtent [&lt;vector&gt;](../types/vector.md) : The extent of the flash. \[Default 0,0,300,300]
 -inputFadeThreshold [&lt;number&gt;](../types/number.md) : The amount of fade between the flash and the target image. The higher the value, the more flash time and the less fade time. \[Default 0.85]
 -inputCenter [&lt;vector&gt;](../types/vector.md) : The x and y position to use as the center of the effect \[Default 150,150]
 -inputStriationContrast [&lt;number&gt;](../types/number.md) : The contrast of the light rays emanating from the flash. \[Default 1.375]
 -inputMaxStriationRadius [&lt;number&gt;](../types/number.md) : The radius of the light rays emanating from the flash. \[Default 2.58]
 -inputImage [&lt;image&gt;](../types/image.md) : The image to use as an input image. For filters that also use a background image, this is the foreground image.

