The `cif` utility can load & run custom Core Image Filters. `Cif` will search the following directories for `bundle` packages.

- Current user directory `$HOME/Library/Application Support/cif/Filters/`
- System directory `/Library/Application Support/cif/Filters/`
- Network Mount directory `/Network/Library/Application Support/cif/Filters/`

## Creating a Kernel

```c
// chromaKeyKernel.cikernel

// Classic Chroma-Key algorithm defined as...
// "alpha = K0 * blue - K1 * green + K2"
kernel vec4 chromaKey(sampler image, vec3 k)
{
    __color pixel = sample(image, samplerCoord(image));
    pixel.a = k.x * pixel.b - k.y * pixel.g + k.z;
    return pixel;
}
```

## Creating a CIFilter

```objc
// MyChromaKeyFilter.h
@import QuartzCore;
@interface MyChromeKeyFilter : CIFilter {
    CIImage * inputImage;
    CIVector * inputConstants;
}
@end

// MyChromaKeyFilter.m
#import "MyChromaKeyFilter.h"

static CIKernel * chromaKeyKernel = nil;

@implementation MyChromeKeyFilter

/**
 Initialize class method communicates to CIF what this filter does.
 */
+(void) initialize
{
  NSDictionary *attributes = @{
    kCIAttributeFilterCategories: @[
      kCICategoryVideo,
      kCICategoryStillImage,
      kCICategoryCompositeOperation,
      kCICategoryColorEffect,
      kCICategoryNonSquarePixels],
    kCIAttributeFilterDisplayName: @"MyChromeKeyFilter",
    kCIAttributeDescription : @"Classic Chroma key algo",
    kCIAttributeFilterName : @"MyChromeKeyFilter"};
    // Register filter to populate CIF run-time
    [CIFilter registerFilterName:@"MyChromeKeyFilter" constructor:(id<CIFilterConstructor>)self classAttributes:attributes];
}

-(id)init
{
    if (chromaKeyKernel == nil) {
        // Load kernel code
        NSBundle * bundle = [NSBundle bundleForClass:[self class]];
        NSString * path = [bundle pathForResource:@"chromaKeyKernel" ofType:@"cikernel"];
        NSString * code = [NSString stringWithContentsOfFile:path encoding:NSUTF8StringEncoding error:nil];
        NSArray * kernels = [CIKernel kernelsWithString:code];
        chromaKeyKernel = kernels[0];
    }
    return [super init];
}

/**
 This method communicates what the behavior of the user input values should be.
 Ensure all `kCIAttributeClass' values are standard
  - CIColor
  - CIImage
  - CINumber
  - CIVector
  - NSData
  - NSString
 */
- (NSDictionary *)customAttributes
{
    return @{
      kCIAttributeFilterName : @"MyChromeKeyFilter",
        kCIInputImageKey : @{
          kCIAttributeDescription : @"The image to apply chroma-key transparency"},
        @"inputConstants" : @{
          kCIAttributeDescription : @"Three K constants",
          kCIAttributeDefault : [CIVector vectorWithX:1.0 Y:1.0 Z:1.0],
          kCIAttributeClass : @"CIVector"}};
}


- (CIImage *)outputImage
{
    CGRect extent = [inputImage extent];
    CISampler * src = [CISampler samplerWithImage: inputImage];
    CIImage * result = [self apply:chromaKeyKernel, src, inputConstants, nil];
    return [result imageByCroppingToRect:extent];
}
@end

```

## Loading the CIFilter into the Bundle

