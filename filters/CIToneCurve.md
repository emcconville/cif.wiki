CIToneCurve
-----------
Adjusts tone response of the R, G, and B channels of an image. The input points are five x,y values that are interpolated using a spline curve.  The curve is applied in a perceptual (gamma 2) version of the working space.

 -inputPoint0 [&lt;vector&gt;](../types/vector.md) :  \[Default 0,0]
 -inputPoint1 [&lt;vector&gt;](../types/vector.md) :  \[Default 0.25,0.25]
 -inputPoint2 [&lt;vector&gt;](../types/vector.md) :  \[Default 0.5,0.5]
 -inputPoint3 [&lt;vector&gt;](../types/vector.md) :  \[Default 0.75,0.75]
 -inputPoint4 [&lt;vector&gt;](../types/vector.md) :  \[Default 1,1]
 -inputImage [&lt;image&gt;](../types/image.md) : The image to use as an input image. For filters that also use a background image, this is the foreground image.

