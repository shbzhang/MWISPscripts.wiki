## Introduction:
* MWISP data are stored in FITS format.  
Each cell (30 x 30 arcmin) contains a 91 x 91 x 16384 datacube and a 91 x 91 RMS image.  
![A sketch](https://pan.cstcloud.cn/s/aSlLEApUQck)  
* Data are summed on a mosaic array weighted on their RMS.  
W_i = 1 / RMS_i^2  
T = Sum( T_i x W_i ) / Sum( W_i )

## Code & Usage:
|    |   File  |  Version  |  Dependencies  |
|--------|--------|--------|-------|
|   **IDL**   |   [level2/mosaic.pro](https://github.com/shbzhang/MWISPscripts/blob/master/level2/mosaic.pro) |  1.8     |    [astrolib](https://idlastro.gsfc.nasa.gov/)    |

```
IDL> mosaic, gl1, gl2, gb1, gb2, velo1, velo2 , sb='U', path='./', /display
```

|    |   File  |  Version  |  Dependencies  |
|--------|--------|--------|-------|
|   **Python**   |   [level2/mosaic.py](https://github.com/shbzhang/MWISPscripts/blob/master/level2/mosaic.py) |  1.9     |    [numpy](https://numpy.org/), [astropy](https://www.astropy.org/)    |

```
>>> import mosaic
>>> mosaic.mosaic(gl1, gl2, gb1, gb2, velo1, velo2, sb='U', path=None, output='mosaic', silent=False, display=False)
```

## Parameters:
### args:
* _gl1, gl2, gb1, gb2_: float scalar. Galactic coordinate range (in _degree_).  
* _velo1, velo2_: float scalar. Velocity range (in **_km/s_**).  
### kws:
* _sb_: string. Sideband, for 12CO, sb='U'; for 13CO, sb='L'; for C18O, sb='L2'
* _path_: list of string. The directories containing datacube and rms files.  
e.g. path=['/share/data/mwisp/G020+00/', '/share/data/mwisp/G030+00/']  
_In Python, you don't have to set this keyword on SASMA._  
_In IDL, paths should end with '/'_
* _display_: bool. Whether to display the process on a window.
* _output_: string. Prefix of file names
* _silent_: bool. Python version only. Whether to suppress message in the terminal.

## Prompts:
### Normal running
```
>>> mosaic.mosaic(84,85,1,2,-10,10)
Mosaic begins:
GL from 84.000000 to 85.000000
GB from 1.000000 to 2.000000
[1/9]Mosaic file /share/data/mwisp/G080+00/0840+010U.fits
[2/9]Mosaic file /share/data/mwisp/G080+00/0840+015U.fits
[3/9]FITS file for 0840+020U does not exist.
[4/9]Mosaic file /share/data/mwisp/G080+00/0845+010U.fits
[5/9]Mosaic file /share/data/mwisp/G080+00/0845+015U.fits
[6/9]Mosaic file /share/data/mwisp/G080+00/0845+020U.fits
[7/9]Mosaic file /share/data/mwisp/G080+00/0850+010U.fits
[8/9]Mosaic file /share/data/mwisp/G080+00/0850+015U.fits
[9/9]Mosaic file /share/data/mwisp/G080+00/0850+020U.fits
Mosaic successfully
Done in 25.046711 seconds.
```
### Abnormal
* Missing RMS file (a warning)  
`RMS file for [cellname] does not exist`
* Velocity provided out of fits range  
`Error - Velocity is out of the channel range!`  
* Wrong datacube format (**please report this to MWISP group**)  
`Error - Inconsistent velocity dimension!`
* No observation  
`Error - No file in the selected region!`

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
