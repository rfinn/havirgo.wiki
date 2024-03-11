

# Coadded Images

# Individual Galaxies

In cutouts directory
```
ls -d VFID* > virgo-cutouts.txt
```

Then build pages in parallel:

```
parallel --eta python ~/github/havirgo/python/build_web_cutouts2.py --oneimage :::: virgo-cutouts.txt
```

```