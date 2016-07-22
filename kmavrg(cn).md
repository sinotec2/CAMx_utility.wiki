###目的    
CAMx模式一般輸出結果為三度空間之架構，然而衛星觀測結果，在空間上則為2度空間之架構，在垂直方向上為一平均之結果。因此在比較時，需要將模擬結果進行垂直方向之平均。　     
###使用    
    kmavrg FILE    
###結果檔案        
[`kmavrg`](https://github.com/sinotec2/CAMx_utility/blob/master/kmavrg.f)執行結果只會產生一個檔，檔名為*FILE***L**，亦為[CAMx(UAM)](https://github.com/sinotec2/camxruns/wiki/CAMx(UAM)%E7%9A%84%E6%AA%94%E6%A1%88%E6%A0%BC%E5%BC%8F)格式檔案。    
###使用範例    
>
[kuang@master con09]$ ls -lh 1009_bs.avrg.grd02    
-rw-rw-r-- 1 kuang kuang 19G Jun 27 04:57 1009_bs.avrg.grd01    
[kuang@master con09]$ [`pick`](https://github.com/sinotec2/CAMx_utility/blob/master/pick.f) 1009_bs.avrg.grd01    
 1009_bs.avrg.grd01    
 BEG & END jules:       10243       10273    
 BEG & END dates:      100831      100930    
 BEG & END times:          20          20    
   120.9900       23.61000               0  -124500.0      -205500.0    
   3000.000       3000.000    
   120.9900       23.61000               0  -124500.0      -205500.0    
   3000.000       3000.000              65          65          **15**           2    
           0   10.00000       40.00000      0.0000000E+00    
   1NO   2NO2   3O3   4SO2   5NH3   6PNO3   7PSO4   8PNH4   9POA  10PEC  11FPRM  12CPRM  13CCRS  14FCRS  15SOA1  16SOA2  17SOA3  18SOA4  19SOA5  20SOA6  21NA  22PCL  23PAR  24ETHA  25MEOH  26ETOH  27ETH  28OLE  29IOLE  30ISOP  31TERP  32FORM  33ALD2  34ALDX  35TOL  36XYL  37PRPA  38BENZ  39ETHY  40ACET  41KET    
[kuang@master con09]$ [`kmavrg`](https://github.com/sinotec2/CAMx_utility/blob/master/kmavrg.f) 1009_bs.avrg.grd01    
[kuang@master con09]$ ls -lh 1009_bs.avrg.grd01L    
-rw-rw-r-- 1 kuang kuang 1.3G Jul 22 10:01 1009_bs.avrg.grd01L    
[kuang@master con09]$ [`pick`](https://github.com/sinotec2/CAMx_utility/blob/master/pick.f) 1009_bs.avrg.grd01L    
 1009_bs.avrg.grd01L    
 BEG & END jules:       10243       10273    
 BEG & END dates:      100831      100930    
 BEG & END times:          20          20    
   120.9900       23.61000               0  -124500.0      -205500.0    
   3000.000       3000.000    
   120.9900       23.61000               0  -124500.0      -205500.0    
   3000.000       3000.000              65          65           **1**           2    
           0   10.00000       40.00000      0.0000000E+00    
   1NO   2NO2   3O3   4SO2   5NH3   6PNO3   7PSO4   8PNH4   9POA  10PEC  11FPRM  12CPRM  13CCRS  14FCRS  15SOA1  16SOA2  17SOA3  18SOA4  19SOA5  20SOA6  21NA  22PCL  23PAR  24ETHA  25MEOH  26ETOH  27ETH  28OLE  29IOLE  30ISOP  31TERP  32FORM  33ALD2  34ALDX  35TOL  36XYL  37PRPA  38BENZ  39ETHY  40ACET  41KET    
 
###平行化版本    
目前版本[kmavrg.f](https://github.com/sinotec2/CAMx_utility/blob/master/kmavrg.f)已經是平行化版本。    
###注意    
####檔案字尾混淆    
[`kmavrg`](https://github.com/sinotec2/CAMx_utility/blob/master/dmavrg.f)結果檔案名稱的字尾和[`slim`](https://github.com/sinotec2/CAMx_utility/blob/master/slim.f)一樣，都是*file***L**，在資料結構上都是屬於2維單層數據，但意義上有所不同，前者是垂直平均，後者是取地面層。所幸衛星數據範圍較大，解析度較低，一般以D2做為比較基準，而後者則為小範圍高解析度，一般以D4為基準，因此還不致造成嚴重混淆。    