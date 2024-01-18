# Continuum Subtraction

Adding more details here to explain the color-based continuum-subtraction process.

*  Reproject legacy g and r images onto the halpha footprint

## Create Color image from reprojected legacy g and r images

* right now this is subtracting the sky, but I think the sky values are mostly zero, so this is probably not necessary for the legacy images.

* the color images is smoothed by convolving with a 20 pix `convolution.Box2DKernel(20)`
* pixels with SNR > 10 in the r-band are retained using the `usemask` flag.  Pixels with r-band $SNR < 10$ are set to `np.nan`. 