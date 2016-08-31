###目的    
求取CAMx模擬結果之最大值，包括時間與空間(3D)。　     
時間尺度上會取前98%大值，以符合規範要求。空間上並不會取前98%大值，而是最大值。    
###使用    
    mxavrg FILE    
###結果檔案        
[`mxavrg`](https://github.com/sinotec2/CAMx_utility/blob/master/mxavrg.f)執行結果會產生兩個檔，檔名為*FILE***M**，亦為[CAMx(UAM)](https://github.com/sinotec2/camxruns/wiki/CAMx(UAM)%E7%9A%84%E6%AA%94%E6%A1%88%E6%A0%BC%E5%BC%8F)格式檔案，    
以及*FILE***M98.dat**，除了各個成分的最大值之外，也將前十大發生時間列出，以便進一步分析評估。    
###使用範例    
>
[kuang@master con09]$ [`pick`](https://github.com/sinotec2/CAMx_utility/blob/master/pick.f) *1009_bs.S.grd02*    
 *1009_bs.S.grd02*    
 BEG & END jules:       10243       10273    
 BEG & END dates:      100831      100930    
 BEG & END times:          20          20    
   120.9900       23.61000               0  -124500.0      -205500.0    
   3000.000       3000.000    
   120.9900       23.61000               0  -124500.0      -205500.0    
   3000.000       3000.000              83         137           1           2    
           0   10.00000       40.00000      0.0000000E+00    
   1O3   2NO2   3SO2   4VOC   5PM25   6PM10   7PNO3   8PSO4    
[kuang@master con09]$ [`mxavrg`](https://github.com/sinotec2/CAMx_utility/blob/master/mxavrg.f) *1009_bs.S.grd02*    
*1009_bs.S.grd02*    
*1009_bs.S.grd02***M**    
 normal end    
       10243   20.00000           10273   20.00000    
    1O3           150.304    
    2NO2          187.570    
    3SO2          216.362    
    4VOC         1090.894    
    5PM25         173.248    
    6PM10         224.399    
    7PNO3          48.910    
    8PSO4          52.877    
[kuang@node01 con09]$ lst    
-rw-rw-r--  1 kuang kuang 2.4K Aug 31 09:11 *1009_bs.S.grd02***M98.dat**        
-rw-rw-r--  1 kuang kuang 357K Aug 31 09:11 *1009_bs.S.grd02***M**    

###平行化版本    
目前版本[mxavrg.f](https://github.com/sinotec2/CAMx_utility/blob/master/mxavrg.f)已經是平行化版本。    
###注意    
####1.有關時間的長短        
程式並會按照時間長短自行計算何為98%大值，若不足1者即為最大值，如全月之日平均值。因此當時間越長，資料筆數越多，98%值越低。    
####2.有關空間的範圍        
程式不會判定是否海上或陸地，必須執行另一支程式[land_avrg.f](https://github.com/sinotec2/CAMx_utility/blob/master/land_avrg.f)之後，再取最大值。    