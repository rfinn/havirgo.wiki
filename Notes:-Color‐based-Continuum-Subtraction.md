# Continuum Subtraction

Adding more details here to explain the color-based continuum-subtraction process.

*  Reproject legacy g and r images onto the halpha footprint

using program [reproject_images_2ha.py](https://github.com/rfinn/havirgo/blob/main/python/reproject_images_2ha.py)
## Create Color image from reprojected legacy g and r images

* right now this is subtracting the sky, but I think the sky values are mostly zero, so this is probably not necessary for the legacy images.

* the color images is smoothed by convolving with a 20 pix `convolution.Box2DKernel(20)`
* pixels with $SNR > 10$ in the r-band are retained using the `usemask` flag.  Pixels with r-band $SNR < 10$ are set to `np.nan`. 
* the reprojected, smoothed color image is saved in the `legacy` subdirectory with the suffix `gr-ha-smooth.fits`

## Create continuum-subtracted images
* read in our r-band and halpha images
* store wcs and pixel scale from halpha image
* define telescope name from the name of the directory
* subtract sky from r and halpha
  * this uses the mask from the halpha gui, so this should mask out other objects, but it will not mask out central galaxy.
  * thus, this might not be the best thing to use.
  * TODO