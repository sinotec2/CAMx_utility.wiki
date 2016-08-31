###Objective    
Multiplcations are applied to all time and all grids of a CAMx avrg file. In such cases as applied a capacity factor to annual-mean avrg file.　     
    
### Usage    
    multavrg FILE mult    
    mult is the multiplier, in free(*) format.    

### Result files     
[`multavrg`](https://github.com/sinotec2/CAMx_utility/blob/master/multavrg.f)will generate only one file, which name is *FILE***mult**, also in [CAMx(UAM)](https://github.com/sinotec2/camxruns/wiki/CAMx(UAM)%E7%9A%84%E6%AA%94%E6%A1%88%E6%A0%BC%E5%BC%8F)format.    

### Usage examples    
>
[kuang@master con09]$ [`mxavrg`](https://github.com/sinotec2/CAMx_utility/blob/master/mxavrg.f) *1009_bs.S.grd02T*    
*1009_bs.S.grd02T*    
*1009_bs.S.grd02T***M**    
 normal end    
       10243   20.00000           10273   20.00000    
    1O3            51.529    
    2NO2           53.387    
    3SO2           43.418    
    4VOC          320.510    
    5PM25          54.615    
    6PM10          68.531    
    7PNO3           7.243    
    8PSO4           6.766    
[kuang@node01 con09]$  [`multavrg`](https://github.com/sinotec2/CAMx_utility/blob/master/multavrg.f) *1009_bs.S.grd02T* **0.9**    
*1009_bs.S.grd02T*    
*1009_bs.S.grd02T***0.9**    
[kuang@node01 con09]$  [`mxavrg`](https://github.com/sinotec2/CAMx_utility/blob/master/mxavrg.f) *1009_bs.S.grd02T***0.9**    
*1009_bs.S.grd02T***0.9**    
*1009_bs.S.grd02T***0.9M**     normal end    
       10243   20.00000           10243   21.00000    
    1O3            46.376    
    2NO2           48.049    
    3SO2           39.076    
    4VOC          288.459    
    5PM25          49.153    
    6PM10          61.678    
    7PNO3           6.518    
    8PSO4           6.089    

### Parallelization    
The current version of [multavrg.f] (https://github.com/sinotec2/CAMx_utility/blob/master/multavrg.f) has been edited in parallelized formulation.    

### Note    
####mult input format    
Since the "mult" will be part of resultant file name, the input format must be carefully treated.