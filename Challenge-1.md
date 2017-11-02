# Making a mock CCD image

This challenge is about writing a complete program to create a reasonably sophisticated plot with `matplotlib` using data randomly generated with `numpy`. It uses ideas from all of the notebooks plus some basic further investigation of the `numpy` and `matplotlib` documentation.

Here is a table:
```
# Name  X       Y       counts     sigma (pixels)
star    40      38      1e3         2
star    50      80      1e4         2
star    13.5    70      2e4         4
star    80      22.3    5e5         3
```

Copy this data verbatim (including the # and the linebreaks) into a file called `challenge_data.txt`.

Each row in the table describes the image of a 'star' on a CCD with (NX,NY) = 100x100 pixels. These images are formed by counting individual photons, given by the 'counts' column (by the way, there is no optics, physics or real photon statistics in this problem at all). 

The distribution of counts for each source is described by a Gaussian kernel around the point X,Y (in pixel coordinates, with 0,0 at the bottom left) with a dispersion given by the `sigma` column, in units of the CCD pixels.

As well as these 'star' images, the image should have a background of Poisson noise with a mean of 10 counts/pixel.

**Challenge:** Write a program, `ccd.py`, that reads this table from the file `challenge_data.txt`, reports the total counts across the whole CCD and maximum count in a single pixel, and produces the following image of the CCD with the four stars on it, in `.png` format. The result should be *as close as possible* to the following. **Note the the colour scale is showing the logarithm (base 10) of the counts.**

```bash
> python ccd.py challenge_data.txt
```

![Challenge Image](https://github.com/apcooper/durham_phd_python/blob/master/data/challenge.png)

```
Total counts:  6.311420e+05
Maximum count: 8.714000e+03
Wrote output to: /Users/andrew/python/tutorial2016/python-durham2017/examples/challenge.png
```

You will probably need the following:

- `numpy.histogram2d`
- `matplotlib.pyplot.imshow`
- A function (from `numpy`) to draw randomly from a 2D Gaussian distribution.
- A similar function to draw from a Poisson distribution.
- A `colorbar` (note the size of the colorbar relative to the plot in the example)

The *colormap* is **viridis**. What is special about this colormap?

The image should look the same if you make it twice.

The orientation of the CCD might prove tricky. Read the documentation of `imshow` carefully.