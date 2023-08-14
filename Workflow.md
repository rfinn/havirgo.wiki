# halphagui

* creates cutouts
* subtracts sky from cutouts
* subtracts continuum based on ZPs in r and Halpha images
* creates mask for objects other than central object
* runs galfit on r-band image
* runs photutils elliptical photometry on r-band and continuum-subtracted H-alpha images using
  * galfit geometry (BA, PA)
  * photutils geometry

# havirgo - post halphagui
## download legacy images
## reproject legacy g and r image to the halpha image
## subtract continuum, using a linear fit of r to halpha based on the g-r color
## measure elliptical photometry on the new continuum-subtracted image (CS-gr) image using photutils

## run elliptical photometry on the g and r images as well.
## create a stellar mass image from g-r imge
## run elliptical photometry on the stellar mass profile
## create a sSFR profile

# Publishing Results to the web

## Coadded Images

## Individual Galaxies