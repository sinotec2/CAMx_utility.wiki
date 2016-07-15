###目的    
CAMx沉降量相關處理程式之一，由逐時.cr檔(CAMx cloud and rain file)中讀取RAINW_GpM3，用以判斷該小時網格所在地是否下雨。    
判斷標準為當降雨量大於0.1 g/M3，則判斷為下雨。輸出結果為2維之整數(2Drain_flag)，也是CAMx(UAM)格式檔案，除本身可以用做模式模擬之偵錯之用，也可以作為沉降量合理性之輔助說明。    
###讀入檔案    
包括3度空間的雲雨檔案(yymmDx.cr)、以及3度空間的氣象要素檔案(yymmDx.3d)，以讀取網格高度之分布(ZGRID_M)。    
###使用    
    raintime FILE    
###結果檔案        
[`dmavrg`](https://github.com/sinotec2/CAMx_utility/blob/master/dmavrg.f)執行結果只會產生一個檔，檔名為*FILE***D**，亦為[CAMx(UAM)](https://github.com/sinotec2/camxruns/wiki/CAMx(UAM)%E7%9A%84%E6%AA%94%E6%A1%88%E6%A0%BC%E5%BC%8F)格式檔案。    
###使用範例    
>
[kuang@master con09]$ [`pick`](https://github.com/sinotec2/CAMx_utility/blob/master/pick.f) 1009_bs.S.grd02    
 1009_bs.S.grd02    
 BEG & END jules:       10243       10273    
 BEG & END dates:      100831      100930    
 BEG & END times:          20          20    
   120.9900       23.61000               0  -124500.0      -205500.0    
   3000.000       3000.000    
   120.9900       23.61000               0  -124500.0      -205500.0    
   3000.000       3000.000              83         137           1           2    
           0   10.00000       40.00000      0.0000000E+00    
   1O3   2NO2   3SO2   4VOC   5PM25   6PM10   7PNO3   8PSO4    
[kuang@master con09]$ [`dmavrg`](https://github.com/sinotec2/CAMx_utility/blob/master/dmavrg.f) 1009_bs.S.grd02    
 1009_bs.S.grd02    
 1009_bs.S.grd02**D**    
 normal end    
[kuang@master con09]$ [`pick`](https://github.com/sinotec2/CAMx_utility/blob/master/pick_avrg.f) 1009_bs.S.grd02D    
 1009_bs.S.grd02D    
 BEG & END jules:       10243       10273    
 BEG & END dates:      100831      100930    
 BEG & END times:           0          23    
   120.9900       23.61000               0  -124500.0      -205500.0    
   3000.000       3000.000    
   120.9900       23.61000               0  -124500.0      -205500.0    
   3000.000       3000.000              83         137           1           2    
           0   10.00000       40.00000      0.0000000E+00    
   1O3D   2NO2D   3SO2D   4VOCD   5PM25D   6PM10D   7PNO3D   8PSO4D   9**O3_DE**    

###平行化版本    
目前版本[dmavrg.f](https://github.com/sinotec2/CAMx_utility/blob/master/dmavrg.f)已經是平行化版本。    
###注意    
####1.不足24小時值的問題    
若是單次模式模擬的開始與結束時間未設在0:00，在求取日均值時，因時數不足將會出現誤差，雖然程式中已經考慮此一情況，以當日實際模擬的小時數做為平均的分母，然因缺某些小時的模擬結果，因此仍然是不正確的平均值。    
建議解決方法：先將所有月份模擬結果連結成全年檔([`cbin`](https://github.com/sinotec2/CAMx_utility/blob/master/cbin_avrg.par.f))    ，再進行[`dmavrg`](https://github.com/sinotec2/CAMx_utility/blob/master/dmavrg.f)，如此則可以消除此一誤差。    
####2.檔案字尾混淆    
[`dmavrg`](https://github.com/sinotec2/CAMx_utility/blob/master/dmavrg.f)結果檔案名稱的字尾和[`depo`](https://github.com/sinotec2/CAMx_utility/blob/master/depo.f)一樣，都是*file***D**，但因沉降量的檔名中一定會有*.depn.*，因此並不會造成混淆。    