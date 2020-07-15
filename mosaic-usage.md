## Introduction:
* MWISP data are stored in FITS format.  
Each cell (30 x 30 arcmin) contains a 91 x 91 x 16384 datacube and a 91 x 91 RMS image.  
![test](https://pan.cstcloud.cn/s/aSlLEApUQck)
![ttt](https://tse1-mm.cn.bing.net/th?id=AMMS_af981ace9f5d5ff93ac809123383b2b4&w=148&h=149&c=8&rs=1&o=5&dpr=2&pid=3.1&rm=2)
* Data are summed on a mosaic array weighted on their RMS.  
W_i = 1 / RMS_i^2  
T = Sum( T_i x W_i ) / Sum( W_i )

## Code:
|    |   FILE  |  VERSION  |  Dependencies  |
|--------|--------|--------|-------|
|   **IDL**   |   [level2/mosaic.pro](https://github.com/shbzhang/MWISPscripts/blob/master/level2/mosaic.pro) |  1.8     |    [astrolib](https://idlastro.gsfc.nasa.gov/)    |
|   **Python**   |   [level2/mosaic.py](https://github.com/shbzhang/MWISPscripts/blob/master/level2/mosaic.py) |  1.9     |    [numpy](https://numpy.org/), [astropy](https://www.astropy.org/)    |

## Usage:
_IDL_  
```
IDL> mosaic, gl1, gl2, gb1, gb2, velo1, velo2 [, sb='U', path='./', /display]
```
_python_
```
>>> import mosaic
>>> mosaic.mosaic(gl1, gl2, gb1, gb2, velo1, velo2, sb='U', path=None, output='mosaic', silent=False, display=False)
```

## Prompt:

## Product:


## Tips:  
gl1, g12, gb1, gb2: units in degree  
velo1, velo2: units in km/s  
path: path=['/share/data/mwisp/G020+00', '/share/data/mwisp/G030+00']  
    _You don't have to set this keyword in python version on SASMA._
