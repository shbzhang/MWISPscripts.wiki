## Introduction:
* Interpolate a datacube along a path,

## Code & Usage
|    |   File  |  Version  |  Dependencies  |
|--------|--------|--------|-------|
|   **IDL**   |   [level2/pvslice.pro](https://github.com/shbzhang/MWISPscripts/blob/master/level2/pvslice.pro) |  2.0     |    [astrolib](https://idlastro.gsfc.nasa.gov/)    |

```
IDL> pvslice, 'XXX.fits', [x1,x2,x3], [y1,y2,y3], width=5, step=0.5, gal=1, spline=0, kernel='', ds9=0
```

|    |   File  |  Version  |  Dependencies  |
|--------|--------|--------|-------|
|   **Python**   |   [level2/pvslice.py](https://github.com/shbzhang/MWISPscripts/blob/master/level2/pvslice.py) |  2.1     |    [numpy](https://numpy.org/), [scipy](https://www.scipy.org/), [astropy](https://www.astropy.org/)    |

```
>>> import pvslice
>>> pvslice.pvslice('XXX.fits', [[x1,x2,x3], [y1,y2,y3]], width=1, step=0.5, spline=False, pathgal=True, kernel=None)
```

## Parameters:
### args:
* fitsfile : str  
the file name of datacube.
* a, d: str or array [IDL]  
if 'd' is not present, 'a' is a string indicates the file name of the path, in "x y" format  
or they shoudl be coordinates of the path, a=[x1,x2,x3,...], d=[y1,y2,y3,...]
* path_coord : str or array-like [python]  
if path_coord is a string, it should be the file name of the path, in "x y" column format  
or it should be a list/tuple/ndarray in [ [x1,x2,x3,...], [y1,y2,y3,...] ] format.
## kws:
* width : int, optional  
the width (in pixel unit) of the belt to be averaged, default is 1.
* step : float, optional  
resample the input slice path with interval of step (in pixel unit), default is 0.5.
* spline : bool, optional  
set to True to do spline interpolation to the input path, the path will become smooth spline. default is False.
* gal: bool, optional [IDL]  
set to 1 if the given a, d are in galactic system
* pathgal : bool, optional [python]  
set to True if the given path_coord is in galactic system, default is True.
* kernel: str [IDL] / function object [python], optional  
If not provided, the pixels on pvslice image are bilinear interpolation of the cube.  
If provided, kernel should be a 2-dimensional function like kernel=f(x,y), normalization is not needed here. The results will be the convolution result of cube and kernel. At the begining of this file, there is an example of gaussian kernel function.  
_WARNING - using kernel keyword will be very time-consuming._

## Prompts:
### Normal running
There will be no prompt  
### Abnormal
* using SPLINE require more than 4 nodes on the path
`Warning - path node < 4, skip SPLINE interpolation.`
* Can't find FITS file for slicing
`Error - fits file does not exist.`

`Error - catalog file does not exits!`
* Invalid parameters
`Error - step must be positive.`
`Error - width must be positive.`

## Products:
e.g. output = 'mosaic'
* `mosaic_U.fits`: a datacube, mosaicked data.  
The following information is appended to the FITS header  
```
HISTORY MOSAIC: Jul 15 2020 12:34:30
HISTORY L from 84.000000 to 85.000000
HISTORY B from 1.000000 to 2.000000
HISTORY V from -10.000000 to 10.000000
HISTORY Mosaic Completeness: [8/9]
```
* `mosaic_U_weight.fits`: an image, summed weights.
* `mosaic_U_rms.fits`: an image, mosaicked rms, or 1/Sqrt(Weight).
* `mosaic_U_coverage.fits`: an image, a coverage image shows which cells are observed (1=observed, 0=not observed).

## Tips:  
* This procedure is only for MWSIP project (-5deg < b < 5deg), not a general one!
* This procedure can extract spectrum (gl1=gl2, gb1=gb2).
