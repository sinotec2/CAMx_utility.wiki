###目的    
以CAMx進行增量模擬，其結果往往需要進行修正，例如年均值進行容量因素校正，必須針對每一時間、每一網格均進行修正。　     
    
###使用    
    multavrg FILE mult    
    mult是乘數，自由(任意*)格式。    

###結果檔案        
[`multavrg`](https://github.com/sinotec2/CAMx_utility/blob/master/multavrg.f)執行結果只會產生一個檔，檔名為*FILE***mult**，亦為[CAMx(UAM)](https://github.com/sinotec2/camxruns/wiki/CAMx(UAM)%E7%9A%84%E6%AA%94%E6%A1%88%E6%A0%BC%E5%BC%8F)格式檔案。    

###使用範例    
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

###平行化版本    
目前版本[multavrg.f](https://github.com/sinotec2/CAMx_utility/blob/master/multavrg.f)已經是平行化版本。    
###注意    
####mult之輸入方式    
雖然mult為自由格式，然而其每一個字元都將會結果檔案檔名之字尾，因此在小數點位與0之選擇上，應特別予以注意。