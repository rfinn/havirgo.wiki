

# Coadded Images

# Individual Galaxies

## Build webpage for cutouts
In order for the webpage to have the right images in the **Next** and **Previous** links, all of the cutouts need to be in the same directory.  This is the case for /data-pool/Halpha/halphagui-output-20230711/cutouts/

I rewrote `build_web_cutouts2.py` so that I can run this is parallel.

Then move to the cutout directory to build the webpages:
```
cd /data-pool/Halpha/halphagui-output-20230711/cutouts/
```

As of now, you will need to edit build_web_cutouts2.py to point to the correct file with the combined halpha results, like `halphagui-output-combined-2024-Jan-04.fits`.  TODO - find the latest output file in an automated way, or call the program to stack the files and then look for the latest one.

### Test one

```
python ~/github/havirgo/python/build_web_cutouts2.py --oneimage VFID3236-NGC2592-BOK-20220425-VFID3248
```

### Run the full sample

and run the code to build the webpage for each cutout:
```
parallel --eta python ~/github/havirgo/python/build_web_cutouts2.py --oneimage :::: virgo-cutouts.txt
```

This one goes pretty fast.  According to the ETA line of the parallel command:
```
ETA: 0s Left: 0 AVG: 0.19s  local:0/718/100%/0.2s 
```
So the correct math is
```
718*.2/60 = 2.39 min
```
Not too bad!

The second time through I got a little longer time:
```
ETA: 0s Left: 0 AVG: 0.28s  local:0/718/100%/0.3s 
```

More recent stats (but a lot of failures...):
```

```

NOTE: a lot of the legacy images did not transfer the first time, or the second or third time, for that matter.  I don't know if this is because I am querying the website too many times.  Would be good to figure out a solution for this...

### To Fill In Galaxies with Missing Legacy Images

For some reason, getting the legacy images fails a lot!  I think it is because I am querying too quickly and exceeded some kind of request rate threshold that is in place.  TODO: revisit email thread about this, and maybe add a delay before each query.  (BTW, I LOVE draco!)

Move to cutouts directory, e.g.:

```
cd /data-pool/Halpha/halphagui-output-20230818/cutouts
```
Then run the following:
```
python ~/github/havirgo/python/runone_cutout_web.py VFID0474-WISEAJ114424.53+605302.6-BOK-20210417-VFID0520
```

## Build index page for cutouts

Move to the html director (`/data-pool/Halpha/html_dev/cutouts`):
```
cd /data-pool/Halpha/html-dev/cutouts/
```

Then run
```
python ~/github/havirgo/python/build_cutout_index.py
```

## Sync webpages to live website
When finished, I move the html files from draco to facultyweb.siena.edu.
```
cd ..
```

```
rsync -avz cutouts fitsxfr.siena.edu:/var/www/html/fits/virgo/.
```


## Older Text

In cutouts directory
```
ls -d VFID* > virgo-cutouts.txt
```

Then build pages in parallel:

```
parallel --eta python ~/github/havirgo/python/build_web_cutouts2.py --oneimage :::: virgo-cutouts.txt
```

```