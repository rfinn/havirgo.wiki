# Summary of halphagui

The main tasks that the halphagui completes are:
* creates cutouts
* subtracts sky from cutouts
* subtracts continuum based on ZPs in r and Halpha images
* creates mask for objects other than central object
* runs galfit on r-band image
* runs photutils elliptical photometry on r-band and continuum-subtracted H-alpha images using
  * galfit geometry (BA, PA)
  * photutils geometry

The procedure for running the halphagui in auto mode is described [here](https://github.com/rfinn/halphagui/wiki/7-Running-gui-in-auto-mode-on-Virgo-Filaments-Sample).
These instructions include downloading the Legacy, WISE and GALEX images.

# havirgo - post halphagui

## Make sure all galaxies have the legacy images


> [!NOTE]
> DONE! Need to wipe legacy images and redownload at the native pixel scale of 0.262 arcsec/pixel.

> [!IMPORTANT]
> Run this is the `virgo` conda environment


```
python ~/github/havirgo/python/get_missing_legacy_cutouts.py
```
## Get Color-Corrected Continuum-Subtracted Image


### reproject legacy g and r image to the halpha image

The program that does this is:
```
reproject_images_2ha.py
```


Run from the cutouts directory that contains a subdirectory for each galaxy. 
```
/data-pool/Halpha/halphagui-output-20230713/cutouts
```

On draco, first make sure that you are in the virgo environment:
```
conda activate virgo
``` 



This is designed to work with `gnu parallel`. To run with parallel, type the following command from the `cutouts` directory to 
create a list of all the subdirectories:
```
ls -d VFID* > virgo-cutouts.txt
```
Note galaxies that were observed more than once will have a directory for each observation.  
* As of 2024-01-12, the file contains 859 lines.
* As of 2024-05-31, the file contains 868 lines.
* As of 2024-07-08, the file contains 870 lines.
* As of 2024-08-05, the file contains 869 lines (after removing VFID3992 which is outside INT footprint).
* As of 2024-08-05, the file contains 868 lines - lol - not sure why the number changed...

 
Then call parallel:
```
parallel --eta  python ~/github/havirgo/python/reproject_images_2ha.py :::: virgo-cutouts.txt 
```

**Problems:**

* This galaxy has a colon in its NED name :(  Should just replace with NGC3190, but how/where to make that switch?
```
CS image - exiting  VFID3551-NGC3190_WLQ2016X0001-INT-20190206-p050/VFID3551-NGC3190_WLQ2016X0001-INT-20190206-p050-CS.fits
```
  * actually, the NED name we are using is for the x-ray source, not the galaxy, so we should strip everything after the colon.
  * this will require updating main table...
  * for now, I can just rename the directory and all the files in it.


Timing information:
```
ETA: 24s Left: 153 AVG: 0.16s  local:48/716/100%/0.2s
ETA: 2s Left: 9 AVG: 0.28s  local:9/860/100%/0.3s   
```
The last few took a long time.  Doubled the average time to complete :(  I hate big cutouts...
```
ETA: 0s Left: 1 AVG: 0.35s  local:1/868/100%/0.3s
```

Final value:
```
ETA: 0s Left: 0 AVG: 0.40s  local:0/869/100%/0.4s
```
### get continuum scale factors
> [!TIP]
> This does not need to be run unless the conscale factors are changed in the google sheet.  

* Move and rename file to remove spaces

```
cd /home/rfinn/research/Virgo/halpha-tables
mv ~/Downloads/halpha-galaxies-including-duplicates\ -\ hagalaxies-including-duplicates.csv hagalaxies-including-duplicates.csv
```

* Then run `parse_cs_factor.py` to calculate the CS scale factors:

```
python ~/github/havirgo/python/parse_cs_factor.py
```

* Copy file with continuum scale factors to draco:
```
cd ~/research/Virgo/halpha-tables
scp conscale_factors.txt draco:/data-pool/Halpha/halphagui-output-20240522/cutouts/.
```

### subtract color-based continuum

The program `subtract_continuum.py` will subtract the continuum, using a linear fit of r to halpha based on the g-r color.

This can be run in parallel, the same way as for `reproject_images_2ha.py`.  



From the cutouts directory on draco, type:
```
cat conscale_factors.txt | parallel --eta --colsep '\t' python ~/github/havirgo/python/subtract_continuum.py {1} {2}
```
> [!NOTE]
> picking this back up 2025-05-20, and noticed that conscale_factors.txt has only 867 lines, where virgo-cutouts.txt has 868 lines.  I don't know which is missing from conscale_factors.txt and why. Wrote `check_conscale_vs_dirnames.py`, and the missing galaxy is VFID2695-WISEAJ133943.29+324346.8-BOK-20220426-VFID2661.  This has a filter correction of 0.49, so I am not going to worry about trying to get this back into the pipeline.

<!--
outdated:
```
parallel --eta  python ~/github/havirgo/python/subtract_continuum.py :::: conscale_factors.txt 
```
-->


This runs pretty quickly, in about 2 min.  Timing info from 2025-05-20 is
```
ETA: 0s Left: 0 AVG: 0.13s  local:0/867/100%/0.1s
```

> [!NOTE]
> I got some errors (masked arrays different sizes) when running this on 2024-July-08.  It could be that something is slightly out of alignment after redoing cutouts (b/c I didn't redownload the legacy images).  This is an issue with the images that were reprojected to halpha.  So ```rm VFID*/legacy/*ha*.fits``` should do the trick.  *No errors when running on 2025-05-20, so I must have remade the reprojected images.*


<!--
Then run Gautam's version that determines scale factor automatically.  Again, from the cutouts directory, type:
```
parallel --eta  python ~/github/havirgo/python/subtract_continuum_auto.py :::: virgo-cutouts.txt 
```


This takes about twice as long, but it still runs pretty quickly (def time to refill coffee):
```
ETA: 0s Left: 0 AVG: 0.51s  local:0/868/100%/0.5s
```
-->
### measure photometry
2024-09-29: continuum values are set, so going to run this now.  Also made edits to fix errors in function to run statmorph on the halpha image.
<!--
doesn't need to run in halphagui venv
> [!IMPORTANT] 
> This must be run in `haphagui` environment `venv`.  
You can have two different terminals with the different environments, or do the following:
```
conda deactivate
source ~/github/halphagui/venv/bin/activate
```
-->

measure elliptical photometry on the new continuum-subtracted image (CS-gr) image using photutils

`get_gr_cont_phot.py`

To test on one galaxy:
```
python ~/github/havirgo/python/get_gr_cont_phot.py VFID0569-NGC5989-BOK-20220424-VFID0607
```

To run on the full sample:
```
parallel --eta  python ~/github/havirgo/python/get_gr_cont_phot.py :::: virgo-cutouts.txt 
```

Updated timing information 2025-05-20 : started at 2:08 PM.
```
ETA: 2828s Left: 634 AVG: 4.47s  local:48/234/100%/4.5s
ETA: 2232s Left: 437 AVG: 5.21s  local:48/431/100%/5.2s
ETA: 1562s Left: 294 AVG: 5.32s  local:48/574/100%/5.4s
ETA: 143s Left: 27 AVG: 5.30s  local:27/841/100%/5.3s
ETA: 0s Left: 0 AVG: 6.26s  local:0/868/100%/6.3s
```

This takes a while, over an hour?  Could look into cutting out some measurements that we are not using anymore, like fitting our own radii and magnitudes...


<!--
```
ETA: 2854s Left: 699 AVG: 4.31s  local:48/169/100%/4.3s 
```
-->
<!--
maybe this is done???
> [!NOTE]
> Need to update to halphagui to the latest versions of photutils and statmorph.
-->

### Stack Output Tables
Then stack the output tables.  From cutouts directory:
```
python ~/github/havirgo/python/stack-cutout-halpha-tables.py
```

Added option to provide a new date:
```
python ~/github/havirgo/python/stack-cutout-halpha-tables.py 2025-May-20
```

On 2025-May-20, getting this output:
```
got a new date to use: 2025-May-20
Found 807 files to stack

getting total number of lines
nlines = 807
filling in output table
writing output table
```

And check to see if any are missing by running the following from cutouts directory:
```
python ~/github/havirgo/python/check_for_csgr_photwrapper_output.py
```

> [!NOTE]
> 2024-09-29 fixed problem in parsing the directory name for a few.  And then commented out part where it calculates the R30, R50 and R90 for image2.  It was taking forever/never finishing, and I don't know how useful these measurements will be.  We have other estimates for these, including R20 and R80 from statmorph.


> [!NOTE]
> 2025-05-20 The program won't complete for about 10 galaxies.  Gets stuck on statmorph.  These are mostly the big galaxies that have super big cutouts.  Could comment out statmorph and see what happens...

```
(virgo) rfinn@draco:/data-pool/Halpha/halphagui-output-20240522/cutouts$ python ~/github/havirgo/python/check_for_csgr_photwrapper_output.py 2025-May-20
got a new date to use: 2025-May-20
Missing halpha-csgr file for VFID1167-MESSIER109-INT-20220501-VFID1168
Missing halpha-csgr file for VFID1212-NGC3953-INT-20220503-VFID1213
Missing halpha-csgr file for VFID1550-MESSIER051a-BOK-20210315-VFID1573
Missing halpha-csgr file for VFID2933-NGC4274-INT-20220505-VFID2935
Missing halpha-csgr file for VFID3095-NGC4559-INT-20220504-VFID3098
Missing halpha-csgr file for VFID5292-NGC5248-INT-20190207-p107
Missing halpha-csgr file for VFID5851-NGC5363-INT-20190206-p120
Missing halpha-csgr file for VFID6033-NGC5566-INT-20190208-p131
Missing halpha-csgr file for VFID6307-NGC5838-INT-20190604-p028
```
Then moved the output file over to my laptop:
```
scp draco:/data-pool/Halpha/halphagui-output-20240522/cutouts/csgr-output-combined-2024-Sep-29.fits .
```
### merge output with output from gui

https://github.com/rfinn/havirgo/blob/main/python/combine_csgr_gui_outputs.py


### run elliptical photometry on the g and r images as well?
run elliptical photometry on the g and r images as well.  Actually, why do I need to do this?

> [!NOTE]
> TODO - not sure if we need this, actually.  I can't remember why I wanted to do it.

## Get Stellar Mass and H-alpha SFR Images and Measure Photometry

### create a stellar mass image from g-r image
We can use the Taylor+2011 prescription here.  Actually, we can't because Taylor+2011 uses (g-i) not (g-r) color.  Will need the g or r image in solar luminosities.

Table 1 : [Du & McGaugh 2020](https://iopscience.iop.org/article/10.3847/1538-3881/aba754) gives a summary table of several different calibrations in terms of (g-r) color, so we can use this.

```
parallel --eta python ~/github/havirgo/python/make_mstar_image.py :::: virgo-cutouts.txt
```

Run time information:
```
ETA: 0s Left: 0 AVG: 0.14s  local:0/868/100%/0.1s 
```

### run elliptical photometry on the stellar mass, SFR, and sSFR images

> [!NOTE] 
> This has to be run in `venv` because it is using the `halphagui` programs.

You can have two different terminals with the different environments, or do the following:
```
conda deactivate
source ~/github/halphagui/venv/bin/activate
```

Then run the code in parallel for the halpha sample:
```
parallel --eta python ~/github/havirgo/python/get_mstar_sfr_phot.py  :::: virgo-cutouts.txt
```

Run time information:
```
ETA: 1s Left: 2 AVG: 0.63s  local:2/866/100%/0.6s
```

Last one is a doozy.  Probably M51...
```
ETA: 0s Left: 0 AVG: 0.71s  local:0/868/100%/0.7s
```

>!WARNING
> The errors in the SFR photometry are not correct and need to be dealt with asap.  I think this is b/c the sfr image is in log scale... 
 could be b/c scaling to SFR makes poisson errors invalid?

