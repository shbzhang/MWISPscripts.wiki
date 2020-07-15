
|    |   FILE  |  VERSION  |  Dependencies  |
|--------|--------|--------|-------|
|   **IDL**   |   [level2/mosaic.pro](https://github.com/shbzhang/MWISPscripts/blob/master/level2/mosaic.pro) |  1.8     |    [astrolib](https://idlastro.gsfc.nasa.gov/)    |
|   **Python**   |   [level2/mosaic.py](https://github.com/shbzhang/MWISPscripts/blob/master/level2/mosaic.py) |  1.9     |    [numpy](https://numpy.org/), [astropy](https://www.astropy.org/)    |

**Usage:**  
_IDL_  
```
IDL> mosaic, gl1, gl2, gb1, gb2, velo1, velo2 [, sb='U', path='./', /display]
```
_python_
```
>>> import mosaic
>>> mosaic.mosaic(gl1, gl2, gb1, gb2, velo1, velo2, sb='U', path=None, output='mosaic', silent=False, display=False)
```

**Some note:**  
gl1, g12, gb1, gb2: units in degree  
velo1, velo2: units in km/s  
path: path=['/share/data/mwisp/G020+00', '/share/data/mwisp/G030+00']  
    _You don't have to set this keyword in python version on SASMA._
